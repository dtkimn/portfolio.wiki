# 1. DATA QUALITY - TABLEAU

## 1.1. Requirement

### 1.1.1. Description

| STT | LOẠI | ĐỐI TƯỢNG | KÝ HIỆU | MÔ TẢ |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Dashboard Title | Logo |||
| 2 | Dashboard Title | Title || Text |
| 3 | Dashboard Title | Ghi chú || Text + tham số ngày cập nhật gần nhất: Lấy max |
| 4 | Filter | Tính chất kiểm tra | @Type | Lấy TBMD_REF_DATA_DTL_R. REF_DATA_NM |
| 5 | Parameter | Loại báo cáo || Fix cứng 04 giá trị: <br> - W: Lấy dữ liệu từ đầu tuần <br> - M: Lấy dữ liệu từ đầu tháng <br> - Y: Lấy dữ liệu từ đầu năm <br> - C: Tùy chọn |
| 6| Parameter | Thời gian từ | @From | Hiển thị theo loại báo cáo: <br> - W: Lấy dữ liệu từ đầu tuần - Ngày đầu tuần của ngày hiện tại <br> - - M: Lấy dữ liệu từ đầu tháng - Ngày đầu tháng của ngày hiện tại <br> - Y: Lấy dữ liệu từ đầu năm - Ngày đầu năm của ngày hiện tại <br> - C: Tùy chọn - Ngày hiện tại |
| 7 | Parameter | Thời gian đến | @To | Ngày hiện tại |
| 8 | Parameter | KPI | @KPI | KPI chất lượng dữ liệu |
| 9 | Chart | Tổng kiểm tra | A | - Bộ đếm: Đếm số bản ghi trong bảng TGDQ_DATA_QAL_LOG_Q theo điều kiện @Type, @From, @To => giá trị A <br> - % = A/A% |
| 10 | Chart | Thành công | B | - Bộ đếm: Đếm số bản ghi trong bảng TGDQ_DATA_QAL_LOG_Q với VLD_STS = 'SUCCESS' theo điều kiện @Type, @From, @To => giá trị B <br> - % = B/A% |
| 11 | Chart | Thất bại | C | - Bộ đếm: Đếm số bản ghi trong bảng TGDQ_DATA_QAL_LOG_Q với VLD_STS = 'FAILED' theo điều kiện @Type, @From, @To => giá trị C <br> - % = C/A% |
| 12 | Chart | Lỗi | D | - Bộ đếm: Đếm số bản ghi trong bảng TGDQ_DATA_QAL_LOG_Q với VLD_STS = 'ERROR' theo điều kiện @Type, @From, @To => giá trị D <br> - % = D/A% |
| 13 | Chart | Mục tiêu || - Hoàn thành: Tỷ lệ thành công tại mục 10 <br> -  Mục tiêu: @KPI |
| 14 | Chart | Nhất quán || Tổng kiểm tra, Thành công, thất bại, lỗi tính tương tự như mục 9,10,11,12 nhưng thêm điều kiện TBMD_REF_DATA_DTL_R. REF_DATA_NM = 'Nhất quán' |
| 15 | Chart | Toàn vẹn || Tổng kiểm tra, Thành công, thất bại, lỗi tính tương tự như mục 9,10,11,12 nhưng thêm điều kiện TBMD_REF_DATA_DTL_R. REF_DATA_NM = 'Toàn vẹn' |
| 16 | Chart | Hợp lệ || Tổng kiểm tra, Thành công, thất bại, lỗi tính tương tự như mục 9,10,11,12 nhưng thêm điều kiện TBMD_REF_DATA_DTL_R. REF_DATA_NM = 'Hợp lệ' |
| 17 | Chart | Chính xác || Tổng kiểm tra, Thành công, thất bại, lỗi tính tương tự như mục 9,10,11,12 nhưng thêm điều kiện TBMD_REF_DATA_DTL_R. REF_DATA_NM = 'Chính xác' |
| 18 | Chart | Duy nhất || Tổng kiểm tra, Thành công, thất bại, lỗi tính tương tự như mục 9,10,11,12 nhưng thêm điều kiện TBMD_REF_DATA_DTL_R. REF_DATA_NM = 'Duy nhất' |
| 19 | Chart | Đầy đủ || Tổng kiểm tra, Thành công, thất bại, lỗi tính tương tự như mục 9,10,11,12 nhưng thêm điều kiện TBMD_REF_DATA_DTL_R. REF_DATA_NM = 'Đầy đủ' |
| 20 | Chart | Kịp thời || Tổng kiểm tra, Thành công, thất bại, lỗi tính tương tự như mục 9,10,11,12 nhưng thêm điều kiện TBMD_REF_DATA_DTL_R. REF_DATA_NM = 'Kịp thời' |
| 21 | Chart | 7 ngày gần nhất || - Trục X: 7 ngày gần nhất trong khoảng @From -> @To <br> - Trục Y: Tỷ lệ thành công tại mục 10 <br> -  Mục tiêu: @KPI |
| 22 | Chart | Schema || - Schema: TGDQ_DATA_QAL_RULE_Q. SCHM_CD <br> - Total: Mục 9 <br> - Success: Mục 10 <br> - Failed: Mục 11 <br> - Error: Mục 12 |

### 1.1.2. ERD

#### ERD

<img width="745" height="233" alt="Image" src="https://github.com/user-attachments/assets/b4885b89-38a1-4c02-93f5-d96112c40dc7" />

#### Data

| STT | BẢNG | MÔ TẢ |
| :--- | :--- | :--- |
| 1 | [TBMD_REF_DATA_DTL_R](https://github.com/dtkimn/portfolio/blob/main/research/dashboard/dataquality/dataset/TBMD_REF_DATA_DTL_R.xlsx) | Lưu thông tin các tính chất kiểm tra |
| 2 | [TGDQ_DATA_QAL_RULE_Q](https://github.com/dtkimn/portfolio/blob/main/research/dashboard/dataquality/dataset/TGDQ_DATA_QAL_RULE_Q.xlsx) | Lưu thông tin chi tiết các quy tắc kiểm tra |
| 3 | [TGDQ_DATA_QAL_LOG_Q](https://github.com/dtkimn/portfolio/blob/main/research/dashboard/dataquality/dataset/TGDQ_DATA_QAL_LOG_Q.xlsx) | Lưu thông tin lịch sử kiểm tra |

### 1.1.3. UI

#### Dashboard

<img width="2256" height="1459" alt="Image" src="https://github.com/user-attachments/assets/8f120b23-f598-4345-94a6-67d9052f711e" />

#### Component

<img width="2256" height="483" alt="Image" src="https://github.com/user-attachments/assets/a237784b-94f5-491f-862e-755b9b0c7039" />

## 1.2. Create Dashboard

### 1.2.1. Filter - Tính chất kiểm tra

### 1.2.2. Filter - Thời gian từ

### 1.2.3. Filter - Thời gian đến

### 1.2.4. Filter - Thống kê báo cáo

### 1.2.5. Label - Tổng kiểm tra

### 1.2.6. Label - Thành công

### 1.2.7. Label - Thất bại

### 1.2.8. Label - Lỗi

### 1.2.9. Gauge Chart - Mục tiêu

### 1.2.10. Donut Chart - Hợp lệ

### 1.2.11. Donut Chart - Nhất quán

### 1.2.12. Donut Chart - Toàn vẹn

### 1.2.13. Donut Chart - Duy nhất

### 1.2.14. Donut Chart - Chính xác

### 1.2.15. Donut Chart - Đầy đủ

### 1.2.16. Donut Chart - Kịp thời

### 1.2.17. Line Chart - Chất lượng dữ liệu 07 ngày gần nhất

### 1.2.18. Bar Chart - Thống kê theo Schema

### 1.2.19. Box Dashboard

### 1.2.20. Header Dashboard

### 1.2.21. Dashboard

## 1.3. Output

### 1.3.1. By year

### 1.3.2. By month

### 1.3.3. By week

### 1.3.4. By date range

### 1.3.5. By inspection type

# 2. REASON FOR LEAVING - POWER BI

## 2.1. Requirement

### 2.1.1. Description

### 2.1.2. ERD

#### ERD

#### Data

### 2.1.3. UI

## 2.2. Create Dashboard

### 2.2.1. Treemap - Thời gian làm việc tại từng đơn vị

### 2.2.1. Stacked Bar Chart - Thời gian làm việc tại từng đơn vị

### 2.2.1. Radar Chart - Khía cạnh công việc tại NGV

### 2.2.1. Radar Chart - Khía cạnh công việc tại MOBIFONE IT

### 2.2.1. Radar Chart - Khía cạnh công việc tại TOPCV

### 2.2.1. Radar Chart - Khía cạnh công việc tại VIETTEL AI

### 2.2.1. Radar Chart - Khía cạnh công việc tại ETC

### 2.2.1. Radar Chart - Khía cạnh công việc tại TECH MOSS

### 2.2.1. Treemap - Khía cạnh công việc tại từng đơn vị

### 2.2.1. Radar Chart - Khía cạnh khác tại NGV

### 2.2.1. Radar Chart - Khía cạnh khác tại MOBIFONE IT

### 2.2.1. Radar Chart - Khía cạnh khác tại TOPCV

### 2.2.1. Radar Chart - Khía cạnh khác tại VIETTEL AI

### 2.2.1. Radar Chart - Khía cạnh khác tại ETC

### 2.2.1. Radar Chart - Khía cạnh khác tại TECH MOSS

### 2.2.1. Treemap - Khía cạnh khác tại từng đơn vị

## 2.3. Output

# 3. APPENDIX

## 3.1. Gauge Chart (TABLEAU)

### 3.1.1. Reference code

#### [1. Achieved >= 50%]
```sql
IF [COMPANY CODE] = "NGV" THEN "Internal"
ELSEIF [COMPANY CODE] = "ETC" THEN "External"
ELSE "Other"
END
```
#### [10. Target < 50%]

#### [11. Surplus < 50%]

#### [12. Filler < 50%]

#### [13. Left Target = 50%]

#### [2. Shortfall > 50%]

#### [3. Right Target = 50%]

#### [4. Target > 50% and <= 100%]

#### [5. Surplus >= 50%]

#### [6. Filler > 50%]

#### [7. Bottom Invisible Half]

#### [8. Achieved < 50%]

#### [9. Shortfall < 50%]

### 3.1.2. Optimized code

#### Display order

#### Cases

#### Code

##### [01_ACHIVED_20]

##### [02_FILLER_21]

##### [03_TARGET_20]

##### [04_SURPLUS_20]

##### [05_FILLER_22]

##### [06_BOTTOM]

##### [07_ACHIVED_10]

##### [08_FILLER_11]

##### [09_TARGET_10]

##### [10_SURPLUS_10]

##### [11_FILLER_12]
