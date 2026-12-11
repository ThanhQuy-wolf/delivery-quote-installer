# Delivery Quote Service

Service báo giá giao hàng chạy độc lập, gắn vào hệ thống microservice của bạn qua HTTP.
Bạn gửi hai địa chỉ (hoặc hai toạ độ), service trả về quãng đường thực tế, thời gian đi và
phí ship. Bên dưới dùng **Goong Maps API**: Autocomplete, Place Detail, Geocoding, Distance
Matrix, Directions.

Thực hiện: Thanh Quy — Seminar môn Kiến trúc hướng dịch vụ (SOA), TDTU.

---

## Cài đặt

### Cách 1 — `setup.exe` (Windows)

1. Vào **[Releases](../../releases/latest)**, tải `setup.exe`.
2. Mở `setup.exe`, chọn thư mục project của bạn. Service được tạo ở
   `<project>\delivery-quote-service`.
3. Chọn nhà cung cấp bản đồ: **Goong Maps** (mặc định) hoặc **Google Maps Platform**. Form chỉ
   hiện ô key của nhà đã chọn: dán `GOONG_API_KEY` hoặc `GOOGLE_MAPS_API_KEY` (key bản đồ nền
   không bắt buộc). Chọn cổng (mặc định 8000), bấm **Cài đặt**.

Trình cài tải đúng bản service đi kèm nó từ Releases (có kiểm tra checksum), ghi `.env`, rồi:

- **Docker đang chạy** → build image và chạy container (`docker compose up -d`).
- **Docker chưa cài hoặc chưa bật** → tạo `.venv`, cài thư viện, chạy uvicorn trong một cửa sổ
  riêng. Cần Python 3.10+. Trình cài không tự bật Docker Desktop.

Xong, nó gọi thử `/api/health` và một lượt gọi nhà cung cấp để báo key dùng được hay không.
Trong thư mục service có `start.bat` / `stop.bat` để bật/tắt về sau. Chạy lại `setup.exe` vào
cùng thư mục là cập nhật hoặc đổi nhà cung cấp; nhà cung cấp và key cũ được điền sẵn, key của
nhà kia và các biến bạn tự thêm trong `.env` được giữ.

> ⚠️ `setup.exe` chưa ký số, Windows SmartScreen có thể chặn lần đầu: **More info → Run
> anyway**. Không muốn chạy exe thì dùng Cách 3.

### Cách 2 — một lệnh trong terminal (macOS, Linux)

```bash
curl -fsSL https://github.com/ThanhQuy-wolf/delivery-quote-installer/releases/latest/download/install.sh | sh
```


Cài không hỏi gì (CI, script dựng máy):

```bash
curl -fsSL https://github.com/ThanhQuy-wolf/delivery-quote-installer/releases/latest/download/install.sh \
  | sh -s -- --headless --target ~/shop --provider goong --api-key <key>
```

Thường gặp trên Linux:

| Trình cài báo | Cách sửa |
|---|---|
| Cần thêm gói venv | `sudo apt install python3.X-venv` (đúng tên trình cài in ra), rồi chạy lại |
| Docker không có quyền | `sudo usermod -aG docker $USER`, đăng xuất rồi đăng nhập lại |
| Thiếu Docker Compose v2 | `sudo apt install docker-compose-plugin`, hoặc chọn chạy bằng Python |

Máy khác (Linux ARM…) chưa có trình cài sẵn: dùng Cách 3.

### Cách 3 — tự cài từ file zip (mọi hệ điều hành)

Tải `delivery-quote-service-<version>.zip` ở Releases, giải nén vào project của bạn rồi:

```bash
cd delivery-quote-service
cp .env.example .env            # điền GOONG_API_KEY (hoặc MAP_PROVIDER=google + GOOGLE_MAPS_API_KEY)

# Chạy bằng Python 3.10+
pip install -r requirements.txt
uvicorn app.main:app --host 0.0.0.0 --port 8000

# …hoặc bằng Docker
docker compose up -d --build
```

### Lấy key Goong

Đăng ký ở <https://account.goong.io> và tạo key:

| Key | Bắt buộc | Dùng cho |
|---|---|---|
| **REST API key** → `GOONG_API_KEY` | Có | Mọi endpoint `/api/...`. Chỉ nằm ở server |
| **Maptiles key** → `GOONG_MAPTILES_KEY` | Không | Trang bản đồ demo ở `/` và `/api/map/config`. Key này tới browser, nên khoá URL trong dashboard Goong (vd `http://localhost:8000/*`) |

### Hoặc dùng Google Maps Platform

Trong Google Cloud Console, project phải gắn **billing account của Maps Platform**, rồi tạo key:

| Key | Bắt buộc | Dùng cho |
|---|---|---|
| **Key server** → `GOOGLE_MAPS_API_KEY` | Có (khi `MAP_PROVIDER=google`) | Bật Places API (New), Geocoding API, Routes API. Chỉ nằm ở server, giới hạn theo IP |
| **Key bản đồ nền** → `GOOGLE_MAPTILES_KEY` | Không | Chỉ bật Map Tiles API. Key này tới browser, nên khoá theo HTTP referrer (vd `http://localhost:8000/*`) |

Google không có xe tải ở Việt Nam: khi dùng Google, `vehicle=truck` trả `400`.

Mọi lời gọi đều tiêu quota của key trong `.env`, nên mỗi hệ thống dùng key của riêng mình.

---

## Dùng như một microservice

### Gắn vào docker-compose có sẵn

```yaml
services:
  delivery-quote:
    build: ./delivery-quote-service
    env_file: ./delivery-quote-service/.env
    restart: unless-stopped
    # Chỉ service trong compose gọi thì không cần ports; mở ra ngoài thì thêm:
    # ports: ["8000:8000"]

  order-service:                  # service của bạn
    environment:
      QUOTE_SERVICE_URL: http://delivery-quote:8000
    depends_on:
      delivery-quote:
        condition: service_healthy   # healthcheck có sẵn trong Dockerfile
```

### Gọi từ service khác

```python
async with httpx.AsyncClient(base_url=os.environ["QUOTE_SERVICE_URL"], timeout=15) as client:
    r = await client.post("/api/quote", json={
        "origin": {"lat": 10.7770, "lng": 106.6953},
        "destination": {"lat": 10.8700, "lng": 106.8030},
        "vehicle": "bike",        # bike | car | taxi | truck
    })
r.json()  # {"distance_km": 18.1, "duration_min": 69, "fee_vnd": 96000, "vehicle": "bike"}

# Một điểm lấy, tối đa 8 điểm giao: thứ tự giao ngắn nhất + giá mọi loại xe trong một lần gọi
r = await client.post("/api/quote/multi", json={
    "pickup": {"lat": 10.7770, "lng": 106.6953},
    "drops": [{"lat": 10.8700, "lng": 106.8030}, {"lat": 10.7626, "lng": 106.6602}],
    "optimize": True,             # False: giao đúng thứ tự trong drops
})
r.json()["order"]     # thứ tự giao, chỉ số trong drops, vd [1, 0]
r.json()["vehicles"]  # [{"vehicle": "bike", "available": true, "fee_vnd": ..., ...}, ...]
```

Tài liệu tương tác: `http://<host>:<cổng>/docs` · đặc tả OpenAPI: `/openapi.json`.

### Các endpoint

| Method | Endpoint | Trả về |
|---|---|---|
| `GET` | `/api/health` | `{status}` |
| `GET` | `/api/places/autocomplete?q=&session=&lat=&lng=` | `[{place_id, description}]` |
| `GET` | `/api/places/detail?place_id=&session=` | `{lat, lng, formatted_address, place_id}` |
| `GET` | `/api/geocode?address=` hoặc `?latlng=` | `{lat, lng, formatted_address, place_id}` |
| `POST` | `/api/quote` | `{distance_km, duration_min, fee_vnd, vehicle}` |
| `POST` | `/api/quote/multi` | `{order, saved_km, vehicles: [{vehicle, available, reason, distance_km, duration_min, base_fee_vnd, distance_fee_vnd, stop_fee_vnd, fee_vnd}], matrix}` |
| `POST` | `/api/route` | `{distance_km, duration_min, vehicle, path: [[lat, lng], …]}`. Body `origin` + `destination`, hoặc `stops` (theo `order` của `/api/quote/multi`) để vẽ cả tuyến |
| `GET` | `/api/map/config` | style bản đồ nền cho MapLibre (cần Maptiles key) |

Mọi lỗi đều theo **RFC 9457** (`application/problem+json`):

```json
{"type":"about:blank","title":"Address not found","status":404,
 "detail":"Goong không tìm thấy địa chỉ nào khớp.","instance":"/api/geocode"}
```

Riêng lỗi validate tham số là `422` của FastAPI, `detail` là một mảng.

### Cấu hình (`.env`)

| Biến | Mặc định | Ý nghĩa |
|---|---|---|
| `MAP_PROVIDER` | `goong` | Nhà cung cấp bản đồ: `goong` hoặc `google` |
| `GOONG_API_KEY` | *(bắt buộc khi dùng Goong)* | REST key của Goong. Thiếu thì service không khởi động |
| `GOONG_MAPTILES_KEY` | *(trống)* | Key bản đồ nền, chỉ cần cho trang demo |
| `GOOGLE_MAPS_API_KEY` | *(bắt buộc khi dùng Google)* | Key server của Google Maps Platform |
| `GOOGLE_MAPTILES_KEY` | *(trống)* | Key Map Tiles API, chỉ cần cho trang demo |
| `PORT` | `8000` | Cổng khi chạy bằng `docker compose` / `start.bat` / `start.sh` |
| `CORS_ORIGINS` | *(trống)* | Frontend nào được gọi thẳng từ trình duyệt, cách nhau bằng dấu phẩy |
| `BIKE_BASE_FEE_VND` / `BIKE_INCLUDED_KM` / `BIKE_FEE_PER_KM_VND` / `BIKE_EXTRA_STOP_FEE_VND` | `15000` / `2` / `5000` / `5000` | Giá xe máy: phí mở cửa đã gồm vài km đầu, mỗi km vượt, mỗi điểm giao thêm. Tương tự `CAR_` (35000/2/12000/10000), `TAXI_` (như ô tô), `TRUCK_` (120000/4/17000/20000) |
| `MATRIX_CONCURRENCY` | `8` | Số request Distance Matrix chạy đồng thời tối đa (1–32) |
| `SUGGESTION_LIMIT` | `6` | Số gợi ý mỗi lần gõ |
| `BIAS_LAT` / `BIAS_LNG` | `10.7769` / `106.7009` | Điểm ưu tiên gợi ý khi client không gửi vị trí |

### Những điều cần biết

- **Session token của Autocomplete:** gửi cùng một `session` (UUID) cho cả phiên gõ, rồi gửi
  lại đúng token đó ở `/api/places/detail`. Không làm vậy thì Goong tính tiền từng lần gõ.
- **Đã có `place_id` thì dùng Place Detail,** đừng geocode lại chuỗi mô tả — geocode là đoán
  lại từ đầu và có thể ra địa điểm khác.
- **Scale:** cache nằm trong bộ nhớ của process; mỗi container một worker, cần chịu tải thì
  chạy thêm container.
- **Bản đồ nền:** truy cập service qua địa chỉ khác `localhost:8000` thì thêm địa chỉ đó vào
  khoá URL của Maptiles key, không thì Goong trả 403.

---

## Tài liệu kèm theo

Có trong thư mục service sau khi cài:

- [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) — vì sao service được chia tầng như vậy,
  vòng đời một request, hợp đồng lỗi, cách tích hợp và mở rộng.
- [`docs/TROUBLESHOOTING.md`](docs/TROUBLESHOOTING.md) — những lỗi thật đã gặp khi làm
  service này và cách sửa.

## Giấy phép

[MIT](LICENSE).
