# SmartContainer AI

**Dự báo nhiệt độ và cảnh báo sớm cho container lạnh vận chuyển trái cây**

Đồ án Smart Logistics của nhóm 8 thành viên. Tài liệu mô tả thiết kế mô phỏng theo Chương 1. Các chỉ tiêu dưới đây là mục tiêu thử nghiệm. Nhóm chưa công bố kết quả huấn luyện hay triển khai thực tế.

> **Câu hỏi nghiên cứu**  
> Trên cùng một chuyến mô phỏng, AI giúp trung tâm điều hành nhận cảnh báo sớm hơn bao nhiêu phút so với cảnh báo theo ngưỡng? Có bao nhiêu lần báo sai và bỏ sót?

[Workflow nghiệp vụ](#workflow) · [Pipeline huấn luyện](#training) · [Pipeline giám sát](#monitoring) · [Dữ liệu](#data) · [Kịch bản demo](#demo) · [Đánh giá](#evaluation)

## Phạm vi

- Mỗi lượt chạy gồm một container lạnh 20 feet (20RF) hoặc 40 feet High Cube (40RH) và một loại trái cây.
- Người dùng chọn hồ sơ có sẵn hoặc tạo hồ sơ mới. Mỗi hồ sơ ghi rõ nguồn thông số, giống, độ chín, nhiệt độ cài đặt và giới hạn dưới, trên. Đánh dấu riêng các giá trị giả định.
- Bộ mô phỏng tạo số đo **nhiệt độ không khí** mỗi phút. AI dự báo tại ba mốc **5, 10 và 15 phút**. Các mốc này tính từ thời điểm tạo dự báo.
- Máy chủ tiếp nhận, lưu và hiển thị cảnh báo. Nhân viên quyết định cách xử lý. Hệ thống không gửi lệnh điều khiển thiết bị lạnh.
- Bộ mô phỏng, mô hình AI và máy chủ có thể chạy trên cùng một máy tính trong buổi trình diễn.

<a id="workflow"></a>

## 1. Workflow nghiệp vụ

**Người thực hiện và điểm ra quyết định** được thể hiện từ khi khai báo lô hàng đến khi kết thúc chuyến.

```mermaid
flowchart TD
    A["Nhà cung cấp khai báo lô hàng"] --> B["Chọn hoặc tạo hồ sơ trái cây"]
    B --> C{"Hồ sơ và ngưỡng hợp lệ?"}
    C -->|Chưa| B
    C -->|Có| D["Kiểm tra tải trọng, thể tích và cách xếp"]
    D --> E{"Có cỡ container phù hợp?"}
    E -->|Không| F["Bổ sung thông tin hoặc chia lô"]
    F --> A
    E -->|Có| G["Điều hành xác nhận 20RF hoặc 40RH"]
    G --> H["Chọn chế độ và bắt đầu chuyến"]
    H --> I["Giám sát và dự báo mỗi phút"]
    I --> J{"Trung tâm nhận cảnh báo mới?"}
    J -->|Có| K["Nhân viên xác nhận và ghi quyết định"]
    J -->|Không| L{"Đã giao hàng?"}
    K --> L
    L -->|Chưa| I
    L -->|Rồi| M["Chốt nhật ký và đánh giá chuyến"]
```

Đề xuất cỡ container là bước hỗ trợ bằng quy tắc. Nhóm kiểm tra cả lối đưa hàng qua cửa, không gian pallet và lưu thông khí. Khi cả hai cỡ phù hợp, mô phỏng ưu tiên 20RF để người dùng xem xét. Nếu chưa đủ dữ liệu, hệ thống yêu cầu bổ sung.

Việc xác nhận cảnh báo chỉ ghi nhận nhân viên đã xem tin. Hệ thống tiếp tục giám sát trong lúc chờ phản hồi. Nhân viên đóng sự kiện sau khi xác minh.

<a id="training"></a>

## 2. Pipeline huấn luyện AI

Nhóm chuẩn bị mô hình trước khi trình diễn. Mỗi chuyến thuộc **duy nhất một tập dữ liệu**. Các đoạn liên tiếp của cùng chuyến không được chia sang nhiều tập.

```mermaid
flowchart TD
    A["Tạo nhiều chuyến mô phỏng có mã riêng"] --> B["Kiểm tra thời gian, đơn vị và số đo thiếu"]
    B --> C["Chia tập theo mã chuyến"]
    C --> D["Huấn luyện"]
    C --> E["Hiệu chỉnh"]
    C --> F["Kiểm thử độc lập"]
    D --> G["Tạo đặc trưng quá khứ và nhãn tương lai"]
    G --> H["Huấn luyện mô hình dự báo"]
    H --> I["Chọn mô hình và quy tắc cảnh báo"]
    E --> I
    I --> J["Cố định mô hình và cấu hình"]
    J --> K["Đánh giá trên chuyến chưa dùng"]
    F --> K
    K --> L["So sánh sai số, báo sớm, báo sai và bỏ sót"]
```

| Thành phần | Quy tắc thiết kế |
|---|---|
| Đầu vào lúc t | Số đo đến phút t, xu hướng gần nhất, nhiệt độ cài đặt, nhiệt độ ngoài trời, trạng thái cửa và nguồn nếu có tín hiệu đo. |
| Nhãn dự báo | Nhiệt độ không khí ở phút t+5, t+10 và t+15 của cùng chuyến. Loại từng nhãn thiếu quan sát đối chiếu. |
| Ngăn lộ dữ liệu | Không đưa lịch sự cố, mã khởi tạo ngẫu nhiên, số đo tương lai hoặc biến nội bộ mà cảm biến không quan sát được vào mô hình. |
| Tiền xử lý | Chỉ học tham số xử lý dữ liệu từ tập huấn luyện. Áp dụng cùng phép biến đổi cho tập hiệu chỉnh, kiểm thử và khi chạy trực tiếp. |
| Đối chứng | So sánh dự báo AI với ngoại suy tuyến tính từ hai số đo cách nhau 5 phút. So sánh thời điểm nhận cảnh báo với phương pháp kiểm tra ngưỡng hiện tại. |

Nhóm chưa chốt thuật toán. Trước khi kiểm thử, cần lưu phiên bản mô hình, danh sách đầu vào, cửa sổ lịch sử và quy tắc cảnh báo để tái lập kết quả.

<a id="monitoring"></a>

## 3. Pipeline giám sát và cảnh báo

Trong mỗi chu kỳ, hệ thống kiểm tra tín hiệu sự cố và số đo hiện tại ngay khi nhận dữ liệu. Nhánh dự báo chỉ chạy khi có đủ lịch sử hợp lệ.

```mermaid
flowchart TD
    A["Bộ mô phỏng tạo bản ghi mỗi phút"] --> B{"Tín hiệu mất nguồn hoặc mở cửa bất thường?"}
    B -->|Có| C["Báo sự cố trực tiếp"]
    B -->|Không| Q["Không phát báo động thiết bị"]
    A --> D{"Số đo nhiệt độ hợp lệ?"}
    D -->|Không| E["Báo thiếu dữ liệu và tạm dừng dự báo"]
    D -->|Có| F{"Số đo đã ngoài giới hạn?"}
    F -->|Có| G["Báo vượt ngưỡng ngay"]
    F -->|Chưa| H{"Đủ lịch sử cho AI?"}
    H -->|Chưa| I["Tiếp tục theo dõi ngưỡng"]
    H -->|Đủ| R{"AI sẵn sàng?"}
    R -->|Không| I
    R -->|Có| J["Dự báo sau 5, 10 và 15 phút"]
    J --> K{"Có dự báo ngoài giới hạn?"}
    K -->|Không| I
    K -->|Có| L["Báo sớm và ghi mốc rủi ro gần nhất"]
    C --> M["Gửi sự kiện có mã duy nhất"]
    E --> M
    G --> M
    L --> M
    M --> N{"Máy chủ xác nhận đã nhận?"}
    N -->|Chưa| O["Lưu hàng chờ và gửi lại cùng mã"]
    O --> M
    N -->|Có| P["Lưu thời điểm nhận và hiển thị trên Dashboard"]
```

- Giá trị bằng giới hạn dưới hoặc trên vẫn nằm trong khoảng cho phép theo quy ước mô phỏng.
- Nếu dự báo sau 10 phút vượt ngưỡng nhưng sau 15 phút trở lại bình thường, hệ thống vẫn cảnh báo ở mốc 10 phút. Đây là mốc dự báo đầu tiên ngoài biên, chưa xác định chính xác phút vượt ngưỡng.
- Máy chủ gộp bản tin trùng mã. Trong lúc chờ gửi lại, bộ mô phỏng vẫn thu thập số đo. Nếu AI chưa sẵn sàng, hệ thống tiếp tục kiểm tra ngưỡng trên số đo hợp lệ.

<a id="data"></a>

## 4. Dữ liệu tối thiểu

Các tên trường sau là quy ước đề xuất để nhóm thống nhất khi lập trình.

| Nhóm dữ liệu | Trường chính | Mục đích |
|---|---|---|
| Hồ sơ trái cây | `profile_id`, `version`, `fruit`, `variety`, `ripeness`, `source` | Xác định hồ sơ áp dụng cho chuyến và nguồn tham khảo. |
| Giới hạn | `setpoint_c`, `min_c`, `max_c` | Giữ cố định trong chuyến, kiểm tra mức cài đặt nằm trong khoảng hợp lệ. |
| Chuyến | `trip_id`, `container_type`, `load_kg`, `volume_m3`, `profile_id`, `version` | Liên kết lô hàng với cấu hình container và hồ sơ. |
| Cảm biến | `trip_id`, `measured_at`, `air_temp_c`, `ambient_c`, `door_open`, `power_on` | Lưu giá trị quan sát theo thời gian. |
| Dự báo | `trip_id`, `issued_at`, `horizon_min`, `predicted_c`, `model_version` | Lưu một bản ghi cho mỗi mốc dự báo. |
| Cảnh báo | `event_id`, `trip_id`, `kind`, `direction`, `sent_at`, `received_at`, `ack_at` | Phân biệt lúc gửi, máy chủ nhận và nhân viên xác nhận. |
| Nhật ký mô phỏng | `trip_id`, `mode`, `seed`, `scenario`, `fault_start`, `fault_end` | Tái lập chuyến và đối chiếu sự cố. Giữ riêng khỏi đầu vào AI. |

<a id="demo"></a>

## 5. Kịch bản trình diễn

| Chế độ | Thao tác | Điểm cần quan sát |
|---|---|---|
| Bình thường | Giữ điều kiện ổn định, thêm dao động nhỏ. | Hệ thống có phát cảnh báo sai hay không? |
| Chủ động | Giảm giả lập hiệu suất làm lạnh khi nguồn vẫn bật, sau đó chọn phục hồi. | AI có cảnh báo trước khi nhiệt độ vượt giới hạn? Máy chủ nhận lúc nào? |
| Ngẫu nhiên có kiểm soát | Lưu cấu hình và mã khởi tạo. Chạy lại cùng chuyến cho các phương pháp. | So sánh công bằng trên cùng diễn biến nhiệt độ và độ trễ truyền tin. |

### Ví dụ đọc nhật ký

Các số liệu dưới đây chỉ minh họa cách tính trên đồng hồ mô phỏng. Giới hạn 3–8°C và mức cài đặt 5°C không phải khuyến nghị bảo quản cho một loại quả cụ thể.

| Giờ mô phỏng | Sự kiện |
|---|---|
| 08:20 | Số đo là 6,5°C. AI dự báo 8,3°C lúc 08:35. Hệ thống phát cảnh báo sớm. |
| 08:21 | Máy chủ nhận cảnh báo sớm. |
| 08:35 | Số đo lần đầu vượt biên trên, đạt 8,4°C. Phương pháp theo ngưỡng phát cảnh báo. |
| 08:36 | Máy chủ nhận cảnh báo theo ngưỡng. |

**Trung tâm có 14 phút trước khi vượt biên** (08:35 trừ 08:21). So với cách theo ngưỡng, trung tâm nhận tin sớm hơn **15 phút** (08:36 trừ 08:21). Hai chỉ số dùng hai mốc kết thúc khác nhau.

<a id="evaluation"></a>

## 6. Đánh giá

Tính một chuỗi số đo liên tục ngoài cùng một biên là một sự kiện. Ghép tối đa một cảnh báo sớm với một sự kiện cùng chuyến, cùng chiều, được máy chủ nhận trong 15 phút trước khi vượt biên. Tin đến đúng lúc hoặc sau khi vượt biên không được tính là báo sớm. Loại các đoạn thiếu dữ liệu đối chiếu khỏi phép tính tương ứng và công bố số đoạn bị loại.

| Chỉ số | Cách tính | Mục tiêu đề xuất |
|---|---|---|
| MAE | Trung bình trị tuyệt đối của chênh lệch dự báo và số đo tại đúng mốc đích. Tính riêng 5, 10 và 15 phút. | ≤ 0,5°C tại mốc 15 phút |
| Thời gian báo trước | Lúc vượt biên trừ lúc máy chủ nhận cảnh báo sớm hợp lệ | Trung vị ≥ 5 phút |
| Recall | Số sự kiện báo sớm đúng / tổng số sự kiện vượt biên có thể đánh giá | ≥ 90% |
| Precision | Số đợt báo sớm đúng / tổng số đợt báo sớm có thể đánh giá | ≥ 85% |
| Lợi thế so với đối chứng | Lúc nhận tin theo ngưỡng trừ lúc nhận tin sớm trên cùng sự kiện | Trung vị dương |
| Tiếp nhận | Số mã sự kiện duy nhất đã nhận / số mã duy nhất đã phát khi kết nối ổn định | 100%, không ghi trùng |

Tách báo mất nguồn, mở cửa và mất dữ liệu khỏi điểm đánh giá AI. Ghi “không áp dụng” khi mẫu số bằng 0. Báo cáo riêng các chuyến 20RF và 40RH, số báo sai, số bỏ sót và số tin chưa tới máy chủ. Kết quả chỉ có giá trị trong phạm vi mô phỏng đã kiểm thử.

## Tài liệu tham chiếu

- [Ratraco Solutions – Giám sát container lạnh](https://ratracosolutions.com/wp-content/uploads/2025/06/brochure-container-lanh-ratraco-solutions.pdf)
- [Maersk – Thông số dung tích và tải trọng container](https://www.maersk.com/support/faqs/cargo-weight-limit)
- [UC Davis – Điều kiện bảo quản xoài theo độ chín](https://postharvest.ucdavis.edu/produce-facts-sheets/mango)

