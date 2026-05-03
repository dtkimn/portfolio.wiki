![image](https://github.com/user-attachments/assets/2289842c-640a-48e7-b163-af3cd32b96aa)

# QUY TRÌNH TẠO DATABASE (ORACLE) CƠ BẢN CHUẨN 3NF
## 1. Bài toán
Bảng `portfolio` - dữ liệu về các dự án đã tham gia.
| FULL_NAME | TIMELINE | COMPANY | PROJECT | START_DATE | END_DATE |
| :--- | ---: | :--- | :--- | :--- | :--- |
| 🗝️ ||🗝️|🗝️|||
| Đoàn Thị Kim Nhung | 2026 | NGV | DG & BI PORTAL - OS MBAMC | 2025-01-01 | 2026-02-28 |
| Đoàn Thị Kim Nhung | 2025 | NGV | SCS PHASE 1 (HRM) - OS MBAMC | 2025-09-01 | 2025-10-31 |
| Đoàn Thị Kim Nhung | 2025 | NGV | GSQTD GW - OS SBV | 2024-08-01 | 2025-03-31 |
| Đoàn Thị Kim Nhung | 2024 | NGV | SCS PHASE 2 (HRM) - OS MBAMC | 2024-05-01 | 2024-07-31 |
| Đoàn Thị Kim Nhung | 2024 | NGV | ZALO BANKING EFUND - PCF | 2024-03-01 | 2024-04-30 |
| Đoàn Thị Kim Nhung | 2023 | MOBIFONE IT | PAYROLL (HRM) | 2023-08-01 | 2023-11-30 |
| Đoàn Thị Kim Nhung | 2023 | MOBIFONE IT | MARKET PLACES (OLAP) | 2022-11-15 | 2023-11-30 |
| Đoàn Thị Kim Nhung | 2022 | TOPCV | HAPPY TIME (OLTP) | 2022-07-01 | 2022-10-31 |
| Đoàn Thị Kim Nhung | 2022 | VIETTEL AI | CHATBOT (AI/CRM) | 2022-01-01 | 2022-05-31 |
| Đoàn Thị Kim Nhung | 2022 | VIETTEL AI | CALLBOT (AI/CRM) | 2021-10-01 | 2022-05-31 |
| Đoàn Thị Kim Nhung | 2021 | ETC | RECREATE SYSTEM MOCKUPS | 2021-07-15 | 2021-08-02 |
| Đoàn Thị Kim Nhung | 2021 | TECHMOSS | KPI IN PAYROLL (HRM) | 2021-06-10 | 2021-07-10 |

**Bảng trên đã đạt chuẩn 3NF (đặt giả thuyết dữ liệu khóa là duy nhất) vì:**
* Đạt chuẩn 1NF do 1 ô chỉ có 1 giá trị.
* Đạt chuẩn 2NF do các cột không phải khóa phụ thuộc hoàn toàn vào khóa chính là {FULL_NAME; COMPANY; PROJECT}.
* Đạt chuẩn 3NF do các cột không có thông tin nào phụ thuộc bắc cầu.
## 2. Phân tích

Bài toán trên đã đạt chuẩn 3NF, nhưng từ đây ta vẫn có thể tách ra các bảng liên quan.

**🗝️ FULL_NAME**
- Phân tích: Đây là Tên đầy đủ của [Nhân viên], do bảng trên là portfolio nên sẽ coi [Nhân viên] là bảng portfolio luôn.
- Bảng 1: `portfolio` - bảng [Nhân viên], đây là *Master Data*.

**🗝️ COMPANY**
- Phân tích: Đây là Tên viết tắt của [Công ty] hay đơn vị làm việc của [Nhân viên].
- Bảng 2: `companies` - bảng [Công ty], đây là *Master Data*.

**🗝️ PROJECT**
- Phân tích: Đây là [Dự án] mà [Nhân viên] làm tại [Công ty]. Tại đây không chỉ mô tả [Dự án] mà còn chú thích thêm về [Dự án] làm cho [Khách hàng] nào, [Dự án] thuộc [Nghiệp vụ] nào, [Dự án] là [Loại hệ thống] hoặc [Kiểu hệ thống] nào. Nên tại đây nên tách thành nhiều bảng để rõ ràng hơn.
- Bảng 3: `projects` - bảng [Dự án], đây là *Master Data*.
- Bảng 4: `customers` - bảng [Khách hàng], đây là *Master Data*.
- Bảng 5: `reference_data_type` - bảng chứa thông tin tham chiếu của [Nghiệp vụ], [Loại hệ thống] và [Kiểu hệ thống], đây là *Reference Data*.
- Bảng 6: `reference_data_detail` - bảng chứa thông tin tham chiếu chi tiết của [Nghiệp vụ], [Loại hệ thống] và [Kiểu hệ thống] do đây đều là những thuộc tính đa trị và đều có những thông tin bổ sung thêm cho chính nó nên tách bảng để đạt chuẩn 2NF/3NF, đây là *Reference Data*.

**TIMELINE**
- Phân tích: Đây là Năm làm việc được lấy từ năm của END_DATE, nên sẽ không có bảng.

**START_DATE, END_DATE**
- Phân tích: Đây là Ngày bắt đầu và Ngày kết thúc của [Nhân viên] tại [Công ty] khi làm [Dự án], 2 ngày này đều phụ thuộc hoàn toàn vào 3 đối tượng này.
- Bảng 7: `companies_portfolio` - bảng này thể hiện mối quan hệ của [Công ty] và [Nhân viên] thông qua [Dự án].

**KHÁC**
- Phân tích: Do [Công ty] có thể làm việc với không hoặc nhiều [Khách hàng] như mấy [Công ty] OS, thì khi này [Công ty] cũng sẽ có mối quan hệ với [Khách hàng] thông qua những [Dự án], và thời gian của [Dự án] của [Công ty] với [Khách hàng] sẽ khác với thời gian [Dự án] của [Công ty] với [Nhân viên] nên sẽ tách bảng riêng.
- Bảng 8: `companies_customers` - bảng này thể hiện mối quan hệ của [Công ty] và [Khách hàng] thông qua [Dự án].

**DANH SÁCH BẢNG**
| STT | BẢNG | LOẠI DỮ LIỆU | MÔ TẢ ||
| ---: | :--- | :--- | :--- | --- |
| 1 | portfolio | Master Data | Thông tin Nhân viên | :blue_heart: |
| 2 | companies | Master Data | Thông tin Công ty | :heart: |
| 3 | projects | Master Data | Thông tin Dự án | :heart: |
| 4 | customers | Master Data | Thông tin Khách hàng | :heart: |
| 5 | reference_data_type | Reference Data | Thông tin Loại dữ liệu tham chiếu | :green_heart: |
| 6 | reference_data_detail | Reference Data | Thông tin Dữ liệu tham chiếu chi tiết | :green_heart: |
| 7 | companies_portfolio || Thông tin mối quan hệ của Công ty, Nhân viên và Dự án | :yellow_heart: |
| 8 | companies_customers || Thông tin mối quan hệ của Công ty, Khách hàng và Dự án | :yellow_heart: |
## 3. Chuẩn hóa
### 3.1. Xác định thông tin
Chú ý: Tại đây sẽ chỉ có những thông tin chính, sẽ không có dữ liệu Ngày tạo, Ngày cập nhật, Người tạo, Người cập nhật,...

`portfolio`
| STT | THUỘC TÍNH | TIẾNG ANH | LOẠI THUỘC TÍNH THỰC TẾ |
| ---: | :--- | :--- | :--- |
| 1 | Căn cước | Identity Card | *Simple, Single-Valued, Key, Stored* |
| 2 | Họ và Tên | Full Name | *Composite, Single-Valued, Descriptive, Stored* |
| 3 | Ngày sinh | Date Of Birth | *Composite, Single-Valued, Descriptive, Stored* |
| 4 | Số điện thoại | Phone Number | *Simple, Multi-Valued, Descriptive, Stored* |
| 5 | Email | Email | *Simple, Multi-Valued, Descriptive, Stored* |
| 6 | Địa chỉ | Address | *Composite, Multi-Valued, Descriptive, Stored* |

`companies`
| STT | THUỘC TÍNH | TIẾNG ANH | LOẠI THUỘC TÍNH THỰC TẾ |
| ---: | :--- | :--- | :--- |
| 1 | Mã số thuế công ty | Company Tax Identification Number | *Simple, Single-Valued, Key, Stored* |
| 2 | Tên viết tắt | Company | *Simple, Single-Valued, Descriptive, Stored* |
| 3 | Tên tiếng Việt | Vietnamese Name | *Simple, Single-Valued, Descriptive, Stored* |
| 4 | Tên quốc tế | English Name | *Simple, Single-Valued, Descriptive, Stored* |
| 5 | Loại hình pháp lý | Legal Entity Type | *Simple, Single-Valued, Descriptive, Stored* |
| 6 | Công ty mẹ | Parent Company | *Simple, Single-Valued, Null, Descriptive, Stored* |
| 7 | Ngày cấp | Issue Date | *Composite, Single-Valued, Descriptive, Stored* |
| 8 | Tình trạng | Status | *Simple, Single-Valued, Descriptive, Stored* |
| 9 | Địa chỉ trụ sở | Head Office Address | *Composite, Single-Valued, Descriptive, Stored* |
| 10 | Ngành nghề KD chính | Main Business Line | *Simple, Single-Valued, Descriptive, Stored* |

`projects`
| STT | THUỘC TÍNH | TIẾNG ANH | LOẠI THUỘC TÍNH THỰC TẾ |
| ---: | :--- | :--- | :--- |
| 1 | Mã định danh dự án | Project Identifier | *Simple, Single-Valued, Key, Stored* |
| 2 | Mã dự án | Project Code | *Simple, Single-Valued, Descriptive, Stored* |
| 3 | Tên dự án | Project Name | *Simple, Single-Valued, Descriptive, Stored* |
| 4 | Mã hệ thống | System Code | *Simple, Single-Valued, Descriptive, Stored* |
| 5 | Loại hệ thống | System Type | *Simple, Single-Valued, Descriptive, Stored* |
| 6 | Loại nghiệp vụ | Business Type | *Simple, Single-Valued, Descriptive, Stored* |

`customers`
| STT | THUỘC TÍNH | TIẾNG ANH | LOẠI THUỘC TÍNH THỰC TẾ |
| ---: | :--- | :--- | :--- |
| 1 | Mã số thuế khách hàng | Customer Tax Identification Number | *Simple, Single-Valued, Key, Stored* |
| 2 | Tên viết tắt | Company | *Simple, Single-Valued, Descriptive, Stored* |
| 3 | Tên tiếng Việt | Vietnamese Name | *Simple, Single-Valued, Descriptive, Stored* |
| 4 | Tên quốc tế | English Name | *Simple, Single-Valued, Descriptive, Stored* |
| 5 | Loại hình pháp lý | Legal Entity Type | *Simple, Single-Valued, Descriptive, Stored* |
| 6 | Công ty mẹ | Parent Company | *Simple, Single-Valued, Null, Descriptive, Stored* |
| 7 | Ngày cấp | Issue Date | *Composite, Single-Valued, Descriptive, Stored* |
| 8 | Tình trạng | Status | *Simple, Single-Valued, Descriptive, Stored* |
| 9 | Địa chỉ trụ sở | Head Office Address | *Composite, Single-Valued, Descriptive, Stored* |
| 10 | Ngành nghề KD chính | Main Business Line | *Simple, Single-Valued, Descriptive, Stored* |

`reference_data_type`
| STT | THUỘC TÍNH | TIẾNG ANH | LOẠI THUỘC TÍNH THỰC TẾ |
| ---: | :--- | :--- | :--- |
| 1 | Mã loại DL tham chiếu | Identification of Reference Data Type | *Simple, Single-Valued, Key, Stored* |
| 2 | Tên loại DL tham chiếu | Reference Data Type Name | *Simple, Single-Valued, Descriptive, Stored* |
| 3 | Mô tả | Description | *Simple, Multi-Valued, Null, Descriptive, Stored* |

`reference_data_detail`
| STT | THUỘC TÍNH | TIẾNG ANH | LOẠI THUỘC TÍNH THỰC TẾ |
| ---: | :--- | :--- | :--- |
| 1 | Mã DL tham chiếu | Identification of Reference Data | *Simple, Single-Valued, Key, Stored* |
| 2 | Mã loại DL tham chiếu | Identification of Reference Data Type | *Simple, Single-Valued, Key, Stored* |
| 3 | Tên DL tham chiếu | Reference Data Name | *Simple, Single-Valued, Descriptive, Stored* |
| 4 | Mô tả | Description | *Simple, Multi-Valued, Null, Descriptive, Stored* |

`companies_portfolio`
| STT | THUỘC TÍNH | TIẾNG ANH | LOẠI THUỘC TÍNH THỰC TẾ |
| ---: | :--- | :--- | :--- |
| 1 | Mã số thuế công ty | Company Tax Identification Number | *Simple, Single-Valued, Key, Stored* |
| 2 | Căn cước | Identity Card | *Simple, Single-Valued, Key, Stored* |
| 3 | Mã định danh dự án | Project Identifier | *Simple, Single-Valued, Key, Stored* |
| 4 | Ngày bắt đầu | Start Date | *Simple, Multi-Valued, Null, Descriptive, Stored* |
| 5 | Ngày kết thúc | End Date | *Simple, Multi-Valued, Null, Descriptive, Stored* |

`companies_customers`
| STT | THUỘC TÍNH | TIẾNG ANH | LOẠI THUỘC TÍNH THỰC TẾ |
| ---: | :--- | :--- | :--- |
| 1 | Mã số thuế công ty | Company Tax Identification Number | *Simple, Single-Valued, Key, Stored* |
| 2 | Mã số thuế khách hàng | Customer Tax Identification Number | *Simple, Single-Valued, Key, Stored* |
| 3 | Mã định danh dự án | Project Identifier | *Simple, Single-Valued, Key, Stored* |
| 4 | Ngày bắt đầu | Start Date | *Simple, Multi-Valued, Null, Descriptive, Stored* |
| 5 | Ngày kết thúc | End Date | *Simple, Multi-Valued, Null, Descriptive, Stored* |

### 3.2. Thuật ngữ
Thuật ngữ (Term) nằm trong *Business Glossary* - đây là nguồn của *Metadata* nằm trong *Data Governance*. 

Thuật ngữ là các từ dùng để cấu thành Thuộc tính.

Tổng hợp các Thuật ngữ từ 8 bảng trên như sau:

| STT | THUẬT NGỮ | MÔ TẢ | VIẾT TẮT |
| ---: | :--- | :--- | :--- |
| 1 | Address | Địa chỉ | ADDR |
| 2 | Birth | Sự sinh | BRTH |
| 3 | Business | Kinh doanh/ Doanh nghiệp/ Nghiệp vụ | BIZ |
| 4 | Card | Thẻ | CRD |
| 5 | Code | Mã | CD |
| 6 | Company | Công ty | CO |
| 7 | Customer | Khách hàng | CUS |
| 8 | Data | Dữ liệu | DATA |
| 9 | Date | Ngày | DT |
| 10 | Date Of Birth | Ngày sinh | DOB |
| 11 | Description | Mô tả | DESCRIP |
| 12 | Email | Thư điện tử | EMAIL |
| 13 | End | Kết thúc | END |
| 14 | English | Tiếng Anh | ENG |
| 15 | Entity | Thực thể/ Đối tượng | ENTI |
| 16 | Full | Đầy | FUL |
| 17 | Full Name | Họ và tên | FUL_NM |
| 18 | Head | Đầu | HEAD |
| 19 | Head Office | Trụ sở chính | HO |
| 20 | Identification | Định danh | ID |
| 21 | Identifier | Định danh | ID |
| 22 | Identity | Danh tính | ID |
| 23 | Identity Card | Căn cước | ID_CRD |
| 24 | Issue | Vấn đề | ISSU |
| 25 | Legal | Pháp lý | LEGAL |
| 26 | Line | Dòng/ Tuyến/ Hàng | LN |
| 27 | Main | Chính/ Chủ yếu/ Mở đầu | MN |
| 28 | Name | Tên | NM |
| 29 | Number | Số | NUM |
| 30 | Of | Của | OF |
| 31 | Office | Văn phòng | OFFIC |
| 32 | Parent | Cha mẹ | PAR |
| 33 | Phone | Điện thoại | PHN |
| 34 | Phone Number | Số điện thoại | PHN_NUM |
| 35 | Project | Dự án | PRJ |
| 36 | Reference | Tham chiếu | REF |
| 37 | Start | Bắt đầu | STR |
| 38 | Status | Trạng thái/ Tình trạng | STS |
| 39 | System | Hệ thống | SYS |
| 40 | Tax | Thuế | TAX |
| 41 | Tax Identification Number | Mã số thuế | TIN |
| 42 | Type | Loại/ Kiểu | TYP |
| 43 | Vietnamese | Tiếng Việt | VIE |

### 3.3. Thuộc tính
Thuộc tính (Attribute) nằm trong *Business Glossary* - đây là nguồn của *Metadata* nằm trong *Data Governance*. 

Thuộc tính được cấu thành từ các Thuật ngữ.

Tổng hợp các Thuộc tính từ 8 bảng trên như sau:

| STT | THUỘC TÍNH | MÔ TẢ | VIẾT TẮT | ĐỘ DÀI TỪ VIẾT TẮT |
| ---: | :--- | :--- | :--- | ---: |
| 1 | Address | Địa chỉ | ADDR | 4 |
| 2 | Business Type | Loại nghiệp vụ | BIZ_TYP | 7 |
| 3 | Company | Tên viết tắt | CO | 2 |
| 4 | Company Tax Identification Number | Mã số thuế công ty | CO_TIN | 6 |
| 5 | Customer Tax Identification Number | Mã số thuế khách hàng | CUS_TIN | 7 |
| 6 | Date Of Birth | Ngày sinh | DOB | 3 |
| 7 | Description | Mô tả | DESCRIP | 7 |
| 8 | Email | Email | EMAIL | 5 |
| 9 | End Date | Ngày kết thúc | END_DT | 6 |
| 10 | English Name | Tên quốc tế | ENG_NM | 6 |
| 11 | Full Name | Họ và Tên | FUL_NM | 6 |
| 12 | Head Office Address | Địa chỉ trụ sở | HO_ADDR | 7 |
| 13 | Identification of Reference Data | Mã DL tham chiếu | REF_DATA_ID | 11 |
| 14 | Identification of Reference Data Type | Mã loại DL tham chiếu | REF_DATA_TYP_ID | 15 |
| 15 | Identity Card | Căn cước | ID_CRD | 6 |
| 16 | Issue Date | Ngày cấp | ISSU_DT | 7 |
| 17 | Legal Entity Type | Loại hình pháp lý | LEGAL_ENTI_TYP | 14 |
| 18 | Main Business Line | Ngành nghề KD chính | MN_BIZ_LN | 9 |
| 19 | Parent Company | Công ty mẹ | PAR_CO | 6 |
| 20 | Phone Number | Số điện thoại | PHN_NUM | 7 |
| 21 | Project Code | Mã dự án | PRJ_CD | 6 |
| 22 | Project Identifier | Mã định danh dự án | PRJ_ID | 6 |
| 23 | Project Name | Tên dự án | PRJ_NM | 6 |
| 24 | Reference Data Name | Tên DL tham chiếu | REF_DATA_NM | 11 |
| 25 | Reference Data Type Name | Tên loại DL tham chiếu | REF_DATA_TYP_NM | 15 |
| 26 | Start Date | Ngày bắt đầu | STR_DT | 6 |
| 27 | Status | Tình trạng | STS | 3 |
| 28 | System Code | Mã hệ thống | SYS_CD | 6 |
| 29 | System Type | Loại hệ thống | SYS_TYP | 7 |
| 30 | Vietnamese Name | Tên tiếng Việt | VIE_NM | 6 |

Chú ý: Độ dài tối đa của Thuộc tính trong Hệ quản trị cơ sở dữ liệu Oracle là 30 ký tự.

## 4. Thiết kế
### 4.1. Định nghĩa bảng
Định nghĩa bảng là một phần của Từ điển dữ liệu (Data Dictionary) - đây là nguồn của *Metadata* nằm trong *Data Governance*.

Định nghĩa bảng mô tả các phần tử dữ liệu trong cơ sở dữ liệu.

`portfolio`: Lưu trữ thông tin Nhân viên.
| STT | THUỘC TÍNH | MÔ TẢ | KIỂU DỮ LIỆU | ĐỘ DÀI | THẬP PHÂN | ĐỊNH DẠNG | KHÓA CHÍNH? | NULL? | GIÁ TRỊ MẶC ĐỊNH |
| ---: | :--- | :--- | :--- | ---: | ---: | :--- | :--- | :--- | :--- |
| 1 | ID_CRD | Căn cước | VARCHAR2 | 16 ||| Y | N ||
| 2 | FUL_NM | Họ và Tên | VARCHAR2 | 128 ||| N | N ||
| 3 | DOB | Ngày sinh | DATE |||| N | N ||
| 4 | PHN_NUM | Số điện thoại | VARCHAR2 | 16 ||| N | N ||
| 5 | EMAIL | Email | VARCHAR2 | 128 ||| N | N ||
| 6 | ADDR | Địa chỉ | VARCHAR2 | 256 ||| N | N ||

`companies`: Lưu trữ thông tin Công ty.
| STT | THUỘC TÍNH | MÔ TẢ | KIỂU DỮ LIỆU | ĐỘ DÀI | THẬP PHÂN | ĐỊNH DẠNG | KHÓA CHÍNH? | NULL? | GIÁ TRỊ MẶC ĐỊNH |
| ---: | :--- | :--- | :--- | ---: | ---: | :--- | :--- | :--- | :--- |
| 1 | CO_TIN | Mã số thuế công ty | VARCHAR2 | 16 ||| Y | N ||
| 2 | CO | Tên viết tắt | VARCHAR2 | 32 ||| N | N ||
| 3 | VIE_NM | Tên tiếng Việt | VARCHAR2 | 128 ||| N | N ||
| 4 | ENG_NM | Tên quốc tế | VARCHAR2 | 128 ||| N | N ||
| 5 | LEGAL_ENTI_TYP | Loại hình pháp lý | VARCHAR2 | 16 ||| N | N ||
| 6 | PAR_CO | Công ty mẹ | VARCHAR2 | 16 ||| N | N ||
| 7 | ISSU_DT | Ngày cấp | DATE |||| N | N ||
| 8 | STS | Tình trạng | VARCHAR2 | 8 ||| N | N |ACTIVE|
| 9 | HO_ADDR | Địa chỉ trụ sở | VARCHAR2 | 256 ||| N | N ||
| 10 | MN_BIZ_LN | Ngành nghề KD chính | VARCHAR2 | 256 ||| N | N ||

Chú ý: Tình trạng sẽ bao gồm 2 trạng thái là 'ACTIVE' - Hoạt động và 'INACTIVE' - Không hoạt động.

*Foreign Key* gồm **LEGAL_ENTI_TYP** và **PAR_CO**.

`projects`: Lưu trữ thông tin Dự án.
| STT | THUỘC TÍNH | MÔ TẢ | KIỂU DỮ LIỆU | ĐỘ DÀI | THẬP PHÂN | ĐỊNH DẠNG | KHÓA CHÍNH? | NULL? | GIÁ TRỊ MẶC ĐỊNH |
| ---: | :--- | :--- | :--- | ---: | ---: | :--- | :--- | :--- | :--- |
| 1 | PRJ_ID | Mã định danh dự án | VARCHAR2 | 8 ||| Y | N ||
| 2 | PRJ_CD | Mã dự án | VARCHAR2 | 128 ||| N | N ||
| 3 | PRJ_NM | Tên dự án | VARCHAR2 | 256 ||| N | N ||
| 4 | SYS_CD | Mã hệ thống | VARCHAR2 | 16 ||| N | N ||
| 5 | SYS_TYP | Loại hệ thống | VARCHAR2 | 16 ||| N | N ||
| 6 | BIZ_TYP | Loại nghiệp vụ | VARCHAR2 | 16 ||| N | N ||

`customers`: Lưu trữ thông tin Khách hàng.
| STT | THUỘC TÍNH | MÔ TẢ | KIỂU DỮ LIỆU | ĐỘ DÀI | THẬP PHÂN | ĐỊNH DẠNG | KHÓA CHÍNH? | NULL? | GIÁ TRỊ MẶC ĐỊNH |
| ---: | :--- | :--- | :--- | ---: | ---: | :--- | :--- | :--- | :--- |
| 1 | CUS_TIN | Mã số thuế khách hàng | VARCHAR2 | 16 ||| Y | N ||
| 2 | CO | Tên viết tắt | VARCHAR2 | 32 ||| N | N ||
| 3 | VIE_NM | Tên tiếng Việt | VARCHAR2 | 128 ||| N | N ||
| 4 | ENG_NM | Tên quốc tế | VARCHAR2 | 128 ||| N | N ||
| 5 | LEGAL_ENTI_TYP | Loại hình pháp lý | VARCHAR2 | 16 ||| N | N ||
| 6 | PAR_CO | Công ty mẹ | VARCHAR2 | 16 ||| N | N ||
| 7 | ISSU_DT | Ngày cấp | DATE |||| N | N ||
| 8 | STS | Tình trạng | VARCHAR2 | 8 ||| N | N |ACTIVE|
| 9 | HO_ADDR | Địa chỉ trụ sở | VARCHAR2 | 256 ||| N | N ||
| 10 | MN_BIZ_LN | Ngành nghề KD chính | VARCHAR2 | 256 ||| N | N ||

Chú ý: Tình trạng sẽ bao gồm 2 trạng thái là 'ACTIVE' - Hoạt động và 'INACTIVE' - Không hoạt động.

*Foreign Key* gồm **LEGAL_ENTI_TYP** và **PAR_CO**.

`reference_data_type`: Lưu trữ thông tin Loại dữ liệu tham chiếu.
| STT | THUỘC TÍNH | MÔ TẢ | KIỂU DỮ LIỆU | ĐỘ DÀI | THẬP PHÂN | ĐỊNH DẠNG | KHÓA CHÍNH? | NULL? | GIÁ TRỊ MẶC ĐỊNH |
| ---: | :--- | :--- | :--- | ---: | ---: | :--- | :--- | :--- | :--- |
| 1 | REF_DATA_TYP_ID | Mã loại DL tham chiếu | VARCHAR2 | 8 ||| Y | N ||
| 2 | REF_DATA_TYP_NM | Tên loại DL tham chiếu | VARCHAR2 | 128 ||| N | N ||
| 3 | DESCRIP | Mô tả | VARCHAR2 | 512 ||| N | Y ||

`reference_data_detail`: Lưu trữ thông tin Dữ liệu tham chiếu chi tiết.
| STT | THUỘC TÍNH | MÔ TẢ | KIỂU DỮ LIỆU | ĐỘ DÀI | THẬP PHÂN | ĐỊNH DẠNG | KHÓA CHÍNH? | NULL? | GIÁ TRỊ MẶC ĐỊNH |
| ---: | :--- | :--- | :--- | ---: | ---: | :--- | :--- | :--- | :--- |
| 1 | REF_DATA_ID | Mã DL tham chiếu | VARCHAR2 | 16 ||| Y | N ||
| 2 | REF_DATA_TYP_ID | Mã loại DL tham chiếu | VARCHAR2 | 8 ||| N | N ||
| 3 | REF_DATA_NM | Tên DL tham chiếu | VARCHAR2 | 128 ||| N | N ||
| 4 | DESCRIP | Mô tả | VARCHAR2 | 512 ||| N | Y ||

Chú ý: *Foreign Key* gồm **REF_DATA_TYP_ID**.

`companies_portfolio`: Lưu trữ thông tin mối quan hệ giữa Công ty, Nhân viên và Dự án.
| STT | THUỘC TÍNH | MÔ TẢ | KIỂU DỮ LIỆU | ĐỘ DÀI | THẬP PHÂN | ĐỊNH DẠNG | KHÓA CHÍNH? | NULL? | GIÁ TRỊ MẶC ĐỊNH |
| ---: | :--- | :--- | :--- | ---: | ---: | :--- | :--- | :--- | :--- |
| 1 | CO_TIN | Mã số thuế công ty | VARCHAR2 | 16 ||| N | N ||
| 2 | ID_CRD | Căn cước | VARCHAR2 | 16 ||| N | N ||
| 3 | PRJ_ID | Mã định danh dự án | VARCHAR2 | 8 ||| N | N ||
| 4 | STR_DT | Ngày bắt đầu | DATE |||| N | Y ||
| 5 | END_DT | Ngày kết thúc | DATE |||| N | Y ||

Chú ý: *Composite Key* gồm bộ 3 là **CO_TIN**, **ID_CRD**, **PRJ_ID**.

Có thể thêm *Surrogate Key* là thuộc tính **ID** chạy tự động theo số thứ tự, nhưng ví dụ này sẽ chỉ nói đến các thuộc tính chính.

`companies_customers`: Lưu trữ thông tin mối quan hệ giữa Công ty, Khách hàng và Dự án.
| STT | THUỘC TÍNH | MÔ TẢ | KIỂU DỮ LIỆU | ĐỘ DÀI | THẬP PHÂN | ĐỊNH DẠNG | KHÓA CHÍNH? | NULL? | GIÁ TRỊ MẶC ĐỊNH |
| ---: | :--- | :--- | :--- | ---: | ---: | :--- | :--- | :--- | :--- |
| 1 | CO_TIN | Mã số thuế công ty | VARCHAR2 | 16 ||| N | N ||
| 2 | CUS_TIN | Mã số thuế khách hàng | VARCHAR2 | 16 ||| N | N ||
| 3 | PRJ_ID | Mã định danh dự án | VARCHAR2 | 8 ||| N | N ||
| 4 | STR_DT | Ngày bắt đầu | DATE |||| N | Y ||
| 5 | END_DT | Ngày kết thúc | DATE |||| N | Y ||

Chú ý: *Composite Key* gồm bộ 3 là **CO_TIN**, **CUS_TIN**, **PRJ_ID**.

Có thể thêm *Surrogate Key* là thuộc tính **ID** chạy tự động theo số thứ tự, nhưng ví dụ này sẽ chỉ nói đến các thuộc tính chính.

### 4.2. Mô hình ERD

#### 4.2.2. ERD logic

![Image](https://github.com/user-attachments/assets/b732a97e-71e1-4787-ab0f-b7630f119a2f)

Thực thể **PORTFOLIO**

![Image](https://github.com/user-attachments/assets/cb07215f-43d3-45b5-98a4-a7d1180fa933)

Thực thể **COMPANIES**

![Image](https://github.com/user-attachments/assets/f5c2729c-8e37-4490-9535-f50592fd1339)

Thực thể **PROJECTS**

![Image](https://github.com/user-attachments/assets/4aacbb42-ae3b-4ed2-a842-a10ba1cd9953)

Thực thể **CUSTOMERS**

![Image](https://github.com/user-attachments/assets/a102051a-0491-4c49-a255-e25019110a77)

Thực thể **REFERENCE_DATA_TYPE**

![Image](https://github.com/user-attachments/assets/4cabb235-2451-4883-b67f-d9fe817968c9)

Thực thể **REFERENCE_DATA_DETAIL**

![Image](https://github.com/user-attachments/assets/51f0e725-198d-4ca6-9148-eca463dd7d4b)

**Mối quan hệ giữa các thực thể**

![Image](https://github.com/user-attachments/assets/f96f2e39-04cb-4043-a279-904cb6700525)

#### 4.2.1. ERD vật lý
![Image](https://github.com/user-attachments/assets/3552a771-226d-40d4-9f96-c2102c95241d)

#### 4.2.2. Diễn giải
Chú ý: Ví dụ này sẽ làm theo lý thuyết, còn trong thực tế các bảng sẽ được thiết kế để phù hợp với từng hệ thống.

:star: `portfolio` - `companies`

**[Nhân viên]**
> Một [Nhân viên] có thể chưa làm việc tại [Công ty] nào.

> Một [Nhân viên] có thể đã/đang làm việc tại một/nhiều [Công ty].

➜ [Nhân viên] và [Công ty] có mối quan hệ 1-0/N.

**[Công ty]**
> Một [Công ty] có thể chưa làm việc với [Nhân viên] nào.

> Một [Công ty] có thể đã/đang làm việc với một/nhiều [Nhân viên].

➜ [Công ty] và [Nhân viên] có mối quan hệ 1-0/N.

**Kết luận:** `portfolio` - `companies` có mối quan hệ 0/N-0/N. 

Khi xuất hiện mối quan hệ N-N, thì sẽ sinh ra 1 bảng trung gian giữa 2 bảng này là `companies_portfolio`.

![Image](https://github.com/user-attachments/assets/27448a5e-3ffa-44bc-89f5-16d4c453be11)

:star: `companies` - `projects`

**[Công ty]**

> Một [Công ty] có thể chưa triển khai [Dự án] nào.

> Một [Công ty] có thể đã/đang triển khai một/nhiều [Dự án].

➜ [Công ty] và [Dự án] có mối quan hệ 1-0/N.

**[Dự án]**

> Một [Dự án] có thể chưa được triển khai tại [Công ty] nào.

> Một [Dự án] có thể đã/đang được triển khai tại một/nhiều [Công ty].

➜ [Dự án] và [Công ty] có mối quan hệ 1-0/N.

**Kết luận:** `companies` - `projects` có mối quan hệ 0/N-0/N. Tách bảng trung gian tương tự 2 bảng `portfolio` & `companies`.

:star: `portfolio` - `projects`

**[Nhân viên]**

> Một [Nhân viên] có thể chưa tham gia [Dự án] nào.

> Một [Nhân viên] có thể đã/đang tham gia một/nhiều [Dự án].

➜ [Nhân viên] và [Dự án] có mối quan hệ 1-0/N.

**[Dự án]**

> Một [Dự án] có thể chưa có [Nhân viên] nào tham gia.

> Một [Dự án] có thể đã/đang có một/nhiều [Nhân viên] tham gia.

➜ [Dự án] và [Nhân viên] có mối quan hệ 1-0/N.

**Kết luận:** `portfolio` - `projects` có mối quan hệ 0/N-0/N. Tách bảng trung gian tương tự 2 bảng `portfolio` & `companies`.

Như vậy, bộ 3 [Công ty], [Nhân viên] và [Dự án] có mối quan hệ với nhau.

Mối quan hệ đều là N-N nên bảng trung gian gộp vào bảng `companies_portfolio`.

![Image](https://github.com/user-attachments/assets/3df0c715-6404-4ee2-a97e-30fb0c68d591)

:star: `companies` - `customers`

**[Công ty]**

> Một [Công ty] có thể không/chưa hợp tác với [Khách hàng] nào.

> Một [Công ty] có thể đã/đang hợp tác với một/nhiều [Khách hàng].

➜ [Công ty] và [Khách hàng] có mối quan hệ 1-0/N.

**[Khách hàng]**

> Một [Khách hàng] có thể không/chưa hợp tác với [Công ty] nào.

> Một [Khách hàng] có thể đã/đang hợp tác với một/nhiều [Công ty].

➜ [Khách hàng] và [Công ty] có mối quan hệ 1-0/N.

**Kết luận:** `companies` - `customers` có mối quan hệ 0/N-0/N

Khi xuất hiện mối quan hệ N-N, thì sẽ sinh ra 1 bảng trung gian giữa 2 bảng này là `companies_customers`.

![Image](https://github.com/user-attachments/assets/eb4b8e76-510e-4c4a-a4ff-fbe46ac70a84)

:star: `companies` - `projects`

**[Công ty]**

> Một [Công ty] có thể chưa triển khai [Dự án] nào.

> Một [Công ty] có thể đã/đang triển khai một/nhiều [Dự án].

➜ [Công ty] và [Dự án] có mối quan hệ 1-0/N.

**[Dự án]**

> Một [Dự án] có thể chưa được triển khai tại [Công ty] nào.

> Một [Dự án] có thể đã/đang được triển khai tại một/nhiều [Công ty].

➜ [Dự án] và [Công ty] có mối quan hệ 1-0/N.

**Kết luận:** `companies` - `projects` có mối quan hệ 0/N-0/N. Tách bảng trung gian tương tự 2 bảng `companies` & `customers`.

:star: `customers` - `projects`

**[Khách hàng]**

> Một [Khách hàng] có thể chưa triển khai [Dự án] nào.

> Một [Khách hàng] có thể đã/đang triển khai một/nhiều [Dự án].

➜ [Khách hàng] và [Dự án] có mối quan hệ 1-0/N.

**[Dự án]**

> Một [Dự án] có thể chưa được triển khai tại đơn vị của [Khách hàng] nào.

> Một [Dự án] có thể đã/đang được triển khai tại một/nhiều đơn vị của [Khách hàng].

➜ [Dự án] và [Khách hàng] có mối quan hệ 1-0/N.

**Kết luận:** `customers` - `projects` có mối quan hệ 0/N-0/N. Tách bảng trung gian tương tự 2 bảng `companies` & `customers`.

Như vậy, bộ 3 [Công ty], [Khách hàng] và [Dự án] có mối quan hệ với nhau.

Mối quan hệ đều là N-N nên bảng trung gian gộp vào bảng `companies_customers`.

![Image](https://github.com/user-attachments/assets/e166eee8-afd8-4d13-8324-ff5e11df7335)

:star: `reference_data_type` - `reference_data_detail`

**[Loại dữ liệu tham chiếu]**

> Một [Loại dữ liệu tham chiếu] có thể chưa có [Dữ liệu tham chiếu chi tiết] nào.

> Một [Loại dữ liệu tham chiếu] có thể đang có một/nhiều [Dữ liệu tham chiếu chi tiết].

➜ [Loại dữ liệu tham chiếu] và [Dữ liệu tham chiếu chi tiết] có mối quan hệ 1-0/N.

**[Dữ liệu tham chiếu]**

> Một [Dữ liệu tham chiếu] phải thuộc vào một [Loại dữ liệu tham chiếu].

➜ [Dữ liệu tham chiếu] và [Loại dữ liệu tham chiếu] có mối quan hệ 1-1.

**Kết luận:** `reference_data_type` - `reference_data_detail` có mối quan hệ 1-0/N.

![Image](https://github.com/user-attachments/assets/e9236c3b-42a9-45e2-b3c8-7966ebbbeacd)

## 5. Tạo Database Oracle
### 5.1. portfolio
#### 5.1.1. CREATE TABLE
```sql
CREATE TABLE PORTFOLIO (
    ID_CRD      VARCHAR2(16 CHAR) PRIMARY KEY,
    FUL_NM      VARCHAR2(128 CHAR) NOT NULL,
    DOB         DATE NOT NULL,
    PHN_NUM     VARCHAR2(16 CHAR) NOT NULL,
    EMAIL       VARCHAR2(128 CHAR) NOT NULL UNIQUE,
    ADDR        VARCHAR2(256 CHAR) NOT NULL
);
```
![Image](https://github.com/user-attachments/assets/b217ecd3-6804-4424-a077-f6692c7ccae8)

#### 5.1.2. INSERT INTO
```sql
INSERT INTO PORTFOLIO (ID_CRD, FUL_NM, DOB, PHN_NUM, EMAIL, ADDR)
VALUES ('001199456789', N'Đoàn Thị Kim Nhung', TO_DATE('1999-05-16','YYYY-MM-DD'), '84393374710', 'nhungdtk160599@gmail.com', N'Xã Chương Dương, Hà Nội');

INSERT INTO PORTFOLIO (ID_CRD, FUL_NM, DOB, PHN_NUM, EMAIL, ADDR)
VALUES ('004009123456', N'Nguyễn Văn Minh', TO_DATE('1995-12-03','YYYY-MM-DD'), '84912345678', 'minhvm031295@gmail.com', N'Phường Hợp Giang, Thành phố Cao Bằng, Cao Bằng');

INSERT INTO PORTFOLIO (ID_CRD, FUL_NM, DOB, PHN_NUM, EMAIL, ADDR)
VALUES ('033198654321', N'Trần Thị Thu Hà', TO_DATE('1990-06-27','YYYY-MM-DD'), '84378904521', 'hatt27t060@gmail.com', N'Phường Hồng Châu, Thành phố Hưng Yên, Hưng Yên');

INSERT INTO PORTFOLIO (ID_CRD, FUL_NM, DOB, PHN_NUM, EMAIL, ADDR)
VALUES ('040003987654', N'Lê Hoàng Nam', TO_DATE('1993-02-05','YYYY-MM-DD'), '84856112903', 'namlh020593@gmail.com', N'Phường Hưng Dũng, Thành phố Vinh, Nghệ An');

INSERT INTO PORTFOLIO (ID_CRD, FUL_NM, DOB, PHN_NUM, EMAIL, ADDR)
VALUES ('022105112233', N'Phạm Ngọc Anh', TO_DATE('1998-07-28','YYYY-MM-DD'), '84703698447', 'anhpn280798@gmail.com', N'Phường Hồng Hải, Thành phố Hạ Long, Quảng Ninh');

COMMIT;
```
![Image](https://github.com/user-attachments/assets/d6d20a76-0124-4467-98c2-246e779147ab)

### 5.2. companies
#### 5.2.1. CREATE TABLE
```sql
CREATE TABLE COMPANIES (
    CO_TIN          VARCHAR2(16 CHAR) PRIMARY KEY,
    CO              VARCHAR2(32 CHAR) NOT NULL,
    VIE_NM          VARCHAR2(128 CHAR) NOT NULL,
    ENG_NM          VARCHAR2(128 CHAR) NOT NULL,
    LEGAL_ENTI_TYP  VARCHAR2(16 CHAR) NOT NULL,
    PAR_CO          VARCHAR2(16 CHAR),
    ISSU_DT         DATE NOT NULL,
    STS             VARCHAR2(8 CHAR) DEFAULT 'ACTIVE' NOT NULL,
    HO_ADDR         VARCHAR2(256 CHAR) NOT NULL,
    MN_BIZ_LN       VARCHAR2(256 CHAR) NOT NULL,
    
    CONSTRAINT CHECK_STS_CO CHECK (STS IN ('ACTIVE', 'INACTIVE'))
);
```
![Image](https://github.com/user-attachments/assets/e11a2645-4b64-4ec9-aca8-f573479e9a46)

#### 5.2.2. INSERT INTO
```sql
INSERT INTO COMPANIES (CO_TIN, CO, VIE_NM, ENG_NM, LEGAL_ENTI_TYP, PAR_CO, ISSU_DT, HO_ADDR, MN_BIZ_LN)
VALUES ('0102730407', 'NGV', N'Công ty Cổ phần NGV', 'NGV CORPORATION', 'REF00004.001', NULL, TO_DATE('2008-04-25','YYYY-MM-DD'), N'Số nhà 24, Phố Hoàng Sâm, Phường Nghĩa Đô, Thành phố Hà Nội, Việt Nam', N'Cung cấp giải pháp phần mềm trong lĩnh vực Tài chính, Ngân hàng');

INSERT INTO COMPANIES (CO_TIN, CO, VIE_NM, ENG_NM, LEGAL_ENTI_TYP, PAR_CO, ISSU_DT, HO_ADDR, MN_BIZ_LN)
VALUES ('0100686209-166', 'MOBIFONE IT', N'Trung tâm Công nghệ Thông tin Mobifone', 'MOBIFONE IT CENTER', 'REF00004.002', '0100686209', TO_DATE('2014-01-24','YYYY-MM-DD'), N'Số 1 Phố Phạm Văn Bạch, Phường Yên Hòa, Thành phố Hà Nội, Việt Nam', N'Hoạt động dịch vụ công nghệ thông tin và dịch vụ liên quan đến máy vi tính');

INSERT INTO COMPANIES (CO_TIN, CO, VIE_NM, ENG_NM, LEGAL_ENTI_TYP, PAR_CO, ISSU_DT, HO_ADDR, MN_BIZ_LN)
VALUES ('0107307178', 'TOPCV', N'Công ty Cổ phần TopCV Việt Nam', 'TOPCV VIET NAM JSC', 'REF00004.001', NULL, TO_DATE('2016-01-21','YYYY-MM-DD'), N'Số 47 Nguyễn Tuân, Phường Thanh Xuân, Thành phố Hà Nội, Việt Nam', N'Lập trình máy vi tính');

INSERT INTO COMPANIES (CO_TIN, CO, VIE_NM, ENG_NM, LEGAL_ENTI_TYP, PAR_CO, ISSU_DT, HO_ADDR, MN_BIZ_LN)
VALUES ('0100109106-520', 'VIETTEL AI', N'Trung tâm Dịch vụ Dữ liệu và Trí tuệ Nhân tạo Viettel', 'VIETTEL AI AND DATA SERVICE CENTER', 'REF00004.002', '0100109106', TO_DATE('2015-06-27','YYYY-MM-DD'), N'Lô D26 Khu đô thị mới Cầu Giấy, Phường Yên Hòa, Thành phố Hà Nội, Việt Nam', N'Hoạt động dịch vụ công nghệ thông tin và dịch vụ liên quan đến máy vi tính');

INSERT INTO COMPANIES (CO_TIN, CO, VIE_NM, ENG_NM, LEGAL_ENTI_TYP, PAR_CO, ISSU_DT, HO_ADDR, MN_BIZ_LN)
VALUES ('0102115419', 'ETC', N'Công ty Cổ phần Hệ thống Công nghệ ETC', 'ETC TECHNOLOGY SYSTEMS JSC', 'REF00004.001', NULL, TO_DATE('2006-12-21','YYYY-MM-DD'), N'Số 2B1 Đầm Trấu, Phường Hai Bà Trưng, Thành phố Hà Nội, Việt Nam', N'Bán buôn máy vi tính, thiết bị ngoại vi và phần mềm');

INSERT INTO COMPANIES (CO_TIN, CO, VIE_NM, ENG_NM, LEGAL_ENTI_TYP, PAR_CO, ISSU_DT, HO_ADDR, MN_BIZ_LN)
VALUES ('0108345031', 'TECH MOSS', N'Công ty Cổ phần Giải pháp Công nghệ MOSS', 'MOSS TECHNOLOGY SOLUTION JSC', 'REF00004.001', NULL, TO_DATE('2018-07-04','YYYY-MM-DD'), N'NO3B-LK46A Khu đất dịch vụ Vạn Phúc, Phường Hà Đông, Thành phố Hà Nội, Việt Nam', N'Xuất bản phần mềm');

INSERT INTO COMPANIES (CO_TIN, CO, VIE_NM, ENG_NM, LEGAL_ENTI_TYP, PAR_CO, ISSU_DT, HO_ADDR, MN_BIZ_LN)
VALUES ('0100109106', 'VIETTEL', N'Tập đoàn Công nghiệp - Viễn thông Quân đội', 'VIETTEL GROUP', 'REF00004.005', NULL, TO_DATE('1998-05-21','YYYY-MM-DD'), N'Lô D26 Khu đô thị mới Cầu Giấy, Phường Cầu Giấy, Thành phố Hà Nội, Việt Nam', N'Hoạt động viễn thông không dây');

INSERT INTO COMPANIES (CO_TIN, CO, VIE_NM, ENG_NM, LEGAL_ENTI_TYP, PAR_CO, ISSU_DT, HO_ADDR, MN_BIZ_LN)
VALUES ('0100686209', 'MOBIFONE', N'Tổng công ty Viễn thông MobiFone', 'MOBIFONE CORPORATION', 'REF00004.005', NULL, TO_DATE('1993-04-16','YYYY-MM-DD'), N'Số 01 phố Phạm Văn Bạch, Phường Cầu Giấy, Thành phố Hà Nội, Việt Nam', N'Hoạt động viễn thông không dây');

INSERT INTO COMPANIES (CO_TIN, CO, VIE_NM, ENG_NM, LEGAL_ENTI_TYP, PAR_CO, ISSU_DT, HO_ADDR, MN_BIZ_LN)
VALUES ('0100283873', 'MB', N'Ngân hàng Thương mại cổ phần Quân đội', 'MILITARY COMMERCIAL JOINT STOCK BANK', 'REF00004.001', NULL, TO_DATE('1998-08-07','YYYY-MM-DD'), N'Số 18 Lê Văn Lương, Thành phố Hà Nội, Việt Nam', N'Hoạt động trung gian tiền tệ khác');

COMMIT;
```
![Image](https://github.com/user-attachments/assets/83d75e63-a46e-41e4-99f9-e49684b8f33b)

![Image](https://github.com/user-attachments/assets/ff5146cb-1b00-46ba-a498-500e144adbdf)

### 5.3. projects
#### 5.3.1. CREATE TABLE
```sql
CREATE TABLE PROJECTS (
    PRJ_ID      VARCHAR2(8 CHAR) PRIMARY KEY,
    PRJ_CD      VARCHAR2(128 CHAR) NOT NULL,
    PRJ_NM      VARCHAR2(256 CHAR) NOT NULL,
    SYS_CD      VARCHAR2(16 CHAR) NOT NULL,
    SYS_TYP     VARCHAR2(16 CHAR) NOT NULL,
    BIZ_TYP     VARCHAR2(16 CHAR) NOT NULL
);
```
![Image](https://github.com/user-attachments/assets/219be2b0-43fd-4cfd-a9b9-5cd5b8ae7c3b)

#### 5.3.2. CREATE SEQUENCE

Tạo số tăng tự động chạy từ 1...n. Với bước nhảy là 1 (số đằng sau hơn số đằng trước 1 đơn vị).

```sql
CREATE SEQUENCE SEQ_PROJECTS
START WITH 1
INCREMENT BY 1
NOCACHE
NOCYCLE;
```
![Image](https://github.com/user-attachments/assets/e90030ff-7a07-4671-997e-2c460c7a423f)

#### 5.3.3. CREATE TRIGGER

Do cấu trúc của Mã dự án là 'PRJXXXXX', trong đó XXXXX là STT chạy từ 1...n đã tạo *Sequence* ở trên.

Tạo hành động sinh Mã dự án tự động theo cấu trúc 'PRJXXXXX'.

```sql
CREATE OR REPLACE TRIGGER TRG_PROJECTS
BEFORE INSERT ON PROJECTS
FOR EACH ROW
BEGIN
    IF :NEW.PRJ_ID IS NULL 
    THEN :NEW.PRJ_ID := 'PRJ' || LPAD(SEQ_PROJECTS.NEXTVAL, 5, '0');
    END IF;
END;
/
```
![Image](https://github.com/user-attachments/assets/e6977663-00e5-4d08-b178-22bd2e4757d8)

![Image](https://github.com/user-attachments/assets/8a645047-5914-4149-8b47-7734e3fd0a8a)

#### 5.3.4. INSERT INTO
```sql
INSERT INTO PROJECTS (PRJ_CD, PRJ_NM, SYS_CD, SYS_TYP, BIZ_TYP)
VALUES ('KPI_IN_PAYROLL',N'Phân hệ tính lương theo KPI','REF00003.007','REF00002.003','REF00001.001');

INSERT INTO PROJECTS (PRJ_CD, PRJ_NM, SYS_CD, SYS_TYP, BIZ_TYP)
VALUES ('RECREATE_SYSTEM_MOCKUPS',N'Vẽ lại Mockup hệ thống','REF00003.004','REF00002.004','REF00001.004');

INSERT INTO PROJECTS (PRJ_CD, PRJ_NM, SYS_CD, SYS_TYP, BIZ_TYP)
VALUES ('CALLBOT',N'Hệ thống gọi điện tự động','REF00003.001','REF00002.003','REF00001.001');

INSERT INTO PROJECTS (PRJ_CD, PRJ_NM, SYS_CD, SYS_TYP, BIZ_TYP)
VALUES ('CHATBOT',N'Hệ thống nhắn tin tự động','REF00003.001','REF00002.003','REF00001.001');

INSERT INTO PROJECTS (PRJ_CD, PRJ_NM, SYS_CD, SYS_TYP, BIZ_TYP)
VALUES ('HAPPY_TIME',N'Hệ thống chấm công tự động','REF00003.007','REF00002.003','REF00001.001');

INSERT INTO PROJECTS (PRJ_CD, PRJ_NM, SYS_CD, SYS_TYP, BIZ_TYP)
VALUES ('MARKET_PLACES',N'Hệ thống quản lý dịch vụ Công nghệ thông tin','REF00003.003','REF00002.003','REF00001.001');

INSERT INTO PROJECTS (PRJ_CD, PRJ_NM, SYS_CD, SYS_TYP, BIZ_TYP)
VALUES ('PAYROLL',N'Công cụ tính lương','REF00003.007','REF00002.003','REF00001.001');

INSERT INTO PROJECTS (PRJ_CD, PRJ_NM, SYS_CD, SYS_TYP, BIZ_TYP)
VALUES ('ZALO_BANKING_EFUND',N'App thanh toán của Quỹ tín dụng','REF00003.003','REF00002.001','REF00001.003');

INSERT INTO PROJECTS (PRJ_CD, PRJ_NM, SYS_CD, SYS_TYP, BIZ_TYP)
VALUES ('SCS_PHASE_1',N'Hệ thống tính năng suất lao động tự động','REF00003.006','REF00002.002','REF00001.003');

INSERT INTO PROJECTS (PRJ_CD, PRJ_NM, SYS_CD, SYS_TYP, BIZ_TYP)
VALUES ('GSQTD',N'Hệ thống giám sát quỹ tín dụng và tổ chức tài chính vi mô','REF00003.008','REF00002.002','REF00001.003');

INSERT INTO PROJECTS (PRJ_CD, PRJ_NM, SYS_CD, SYS_TYP, BIZ_TYP)
VALUES ('SCS_PHASE_2',N'Hệ thống tính năng suất lao động tự động','REF00003.006','REF00002.002','REF00001.003');

INSERT INTO PROJECTS (PRJ_CD, PRJ_NM, SYS_CD, SYS_TYP, BIZ_TYP)
VALUES ('DG_BI_PORTAL',N'Công cụ quản trị dữ liệu và khai thác báo cáo','REF00003.005','REF00002.002','REF00001.002');

COMMIT;
```
![Image](https://github.com/user-attachments/assets/f59331bf-3e31-4b67-8414-e5c4ec2e4cd9)

### 5.4. customers
#### 5.4.1. CREATE TABLE
```sql
CREATE TABLE CUSTOMERS (
    CUS_TIN         VARCHAR2(16 CHAR) PRIMARY KEY,
    CO              VARCHAR2(32 CHAR) NOT NULL,
    VIE_NM          VARCHAR2(128 CHAR) NOT NULL,
    ENG_NM          VARCHAR2(128 CHAR) NOT NULL,
    LEGAL_ENTI_TYP  VARCHAR2(16 CHAR) NOT NULL,
    PAR_CO          VARCHAR2(16 CHAR),
    ISSU_DT         DATE NOT NULL,
    STS             VARCHAR2(8 CHAR) DEFAULT 'ACTIVE' NOT NULL,
    HO_ADDR         VARCHAR2(256 CHAR) NOT NULL,
    MN_BIZ_LN       VARCHAR2(256 CHAR) NOT NULL,
    
    CONSTRAINT CHECK_STS_CUS CHECK (STS IN ('ACTIVE', 'INACTIVE'))
);
```
![Image](https://github.com/user-attachments/assets/5f60c595-f139-4e18-9919-4125835359ad)

#### 5.4.2. INSERT INTO
```sql
INSERT INTO CUSTOMERS (CUS_TIN, CO, VIE_NM, ENG_NM, LEGAL_ENTI_TYP, PAR_CO, ISSU_DT, HO_ADDR, MN_BIZ_LN)
VALUES ('0100930778', 'SBV', N'Ngân hàng Nhà nước Việt Nam', 'THE STATE BANK OF VIET NAM', 'REF00004.003', NULL, TO_DATE('1951-05-06','YYYY-MM-DD'), N'Số 49, Phố Lý Thái Tổ, Phường Hoàn Kiếm, Thành phố Hà Nội, Việt Nam', N'Cung cấp giải pháp phần mềm trong lĩnh vực Tài chính, Ngân hàng');

INSERT INTO CUSTOMERS (CUS_TIN, CO, VIE_NM, ENG_NM, LEGAL_ENTI_TYP, PAR_CO, ISSU_DT, HO_ADDR, MN_BIZ_LN)
VALUES ('0105281799', 'MBAMC', N'Công ty TNHH Quản lý nợ và Khai thác tài sản NHTMCP Quân đội', 'MILITARY BANK ASSETS MANAGEMENT COMPANY LIMITED', 'REF00004.004', '0100283873', TO_DATE('2002-11-20','YYYY-MM-DD'), N'Số 3 Liễu Giai, Phường Ngọc Hà, Thành phố Hà Nội, Việt Nam', N'Hoạt động hỗ trợ dịch vụ tài chính chưa được phân vào đâu');

COMMIT;
```
![Image](https://github.com/user-attachments/assets/24453349-2e99-404c-9d96-82329db884bc)

![Image](https://github.com/user-attachments/assets/51cd7233-b293-4503-9ad7-68f718e4806c)

### 5.5. reference_data_type
#### 5.5.1. CREATE TABLE
```sql
CREATE TABLE REFERENCE_DATA_TYPE (
    REF_DATA_TYP_ID     VARCHAR2(8 CHAR) PRIMARY KEY,
    REF_DATA_TYP_NM     VARCHAR2(128 CHAR) NOT NULL,
    DESCRIP             VARCHAR2(512 CHAR)
);
```
![Image](https://github.com/user-attachments/assets/38396996-7f02-4c4d-8d6b-dd78b9e12396)

#### 5.5.2. CREATE SEQUENCE

Tạo số tăng tự động chạy từ 1...n. Với bước nhảy là 1 (số đằng sau hơn số đằng trước 1 đơn vị).

```sql
CREATE SEQUENCE SEQ_REFERENCE_DATA_TYPE
START WITH 1
INCREMENT BY 1
NOCACHE
NOCYCLE;
```
![Image](https://github.com/user-attachments/assets/0cab4b4c-ad73-42cd-aee6-4facb3251201)

#### 5.5.3. CREATE TRIGGER

Do cấu trúc của Mã loại dữ liệu tham chiếu là 'REFXXXXX', trong đó XXXXX là STT chạy từ 1...n đã tạo *Sequence* ở trên.

Tạo hành động sinh Mã loại dữ liệu tham chiếu tự động theo cấu trúc 'REFXXXXX'.

```sql
CREATE OR REPLACE TRIGGER TRG_REFERENCE_DATA_TYPE
BEFORE INSERT ON REFERENCE_DATA_TYPE
FOR EACH ROW
BEGIN
    IF :NEW.REF_DATA_TYP_ID IS NULL 
    THEN :NEW.REF_DATA_TYP_ID := 'REF' || LPAD(SEQ_REFERENCE_DATA_TYPE.NEXTVAL, 5, '0');
    END IF;
END;
/
```
![Image](https://github.com/user-attachments/assets/8f38a1c9-7e93-4cac-ae58-56c40b31ce27)

![Image](https://github.com/user-attachments/assets/003a7b25-a6fc-4fc8-ba4e-a2c876eda412)

#### 5.5.4. INSERT INTO
```sql
INSERT INTO REFERENCE_DATA_TYPE (REF_DATA_TYP_NM, DESCRIP)
VALUES ('Business Type', N'Loại nghiệp vụ');

INSERT INTO REFERENCE_DATA_TYPE (REF_DATA_TYP_NM, DESCRIP)
VALUES ('System Type', N'Loại hệ thống');

INSERT INTO REFERENCE_DATA_TYPE (REF_DATA_TYP_NM, DESCRIP)
VALUES ('System Code', N'Mã hệ thống');

INSERT INTO REFERENCE_DATA_TYPE (REF_DATA_TYP_NM, DESCRIP)
VALUES ('Legal Entity Type', N'Loại hình pháp lý');
    
COMMIT;
```
![Image](https://github.com/user-attachments/assets/51d8e291-e79c-456a-a2d5-db8d8ebf9318)

### 5.6. reference_data_detail
#### 5.6.1. CREATE TABLE
```sql
CREATE TABLE REFERENCE_DATA_DETAIL (
    REF_DATA_ID         VARCHAR2(16 CHAR) PRIMARY KEY,
    REF_DATA_TYP_ID     VARCHAR2(8 CHAR) NOT NULL,
    REF_DATA_NM         VARCHAR2(128 CHAR) NOT NULL,
    DESCRIP             VARCHAR2(512 CHAR)
);
```
![Image](https://github.com/user-attachments/assets/e842b9e8-0dcf-4ce3-ae99-cecc4fe93558)

#### 5.6.2. CREATE TABLE (SEQUENCE)

Tương tự như *Sequence* nhưng lưu dưới dạng Table.

```sql
CREATE TABLE REF_DATA_COUNTER (
    REF_DATA_TYP_ID  VARCHAR2(8 CHAR) PRIMARY KEY,
    CUR_NO           NUMBER NOT NULL
);
```
![Image](https://github.com/user-attachments/assets/bd9c2c25-d5f8-43a2-8658-7a3e48cfc4e6)

![Image](https://github.com/user-attachments/assets/c230525f-d44e-416c-96a8-ad11a5abe296)

#### 5.6.3. CREATE TRIGGER
```sql
CREATE OR REPLACE TRIGGER TRG_REFERENCE_DATA_DETAIL
BEFORE INSERT ON REFERENCE_DATA_DETAIL
FOR EACH ROW
DECLARE
    v_no NUMBER;
BEGIN
    -- Lấy số hiện tại của REF (và khóa dòng)
    SELECT CUR_NO
    INTO v_no
    FROM REF_DATA_COUNTER
    WHERE REF_DATA_TYP_ID = :NEW.REF_DATA_TYP_ID
    FOR UPDATE;

    -- Tăng số thứ tự
    v_no := v_no + 1;

    -- Cập nhật lại counter
    UPDATE REF_DATA_COUNTER
    SET CUR_NO = v_no
    WHERE REF_DATA_TYP_ID = :NEW.REF_DATA_TYP_ID;

    -- Gán ID cho bản ghi mới
    :NEW.REF_DATA_ID := :NEW.REF_DATA_TYP_ID || '.' || LPAD(v_no, 3, '0');

EXCEPTION
    -- Trường hợp REF chưa tồn tại trong counter
    WHEN NO_DATA_FOUND THEN
        INSERT INTO REF_DATA_COUNTER (REF_DATA_TYP_ID, CUR_NO)
        VALUES (:NEW.REF_DATA_TYP_ID, 1);

        :NEW.REF_DATA_ID := :NEW.REF_DATA_TYP_ID || '.001';
END;
/
```
![Image](https://github.com/user-attachments/assets/98afeca8-2828-49e4-b112-b699bd2d8fd2)

![Image](https://github.com/user-attachments/assets/dbd67164-5d26-4ad5-ac03-d260ba4dfe1a)

#### 5.6.4. INSERT INTO
```sql
SET DEFINE OFF; --Để insert dữ liệu có ký tự đặc biệt

INSERT INTO REFERENCE_DATA_DETAIL (REF_DATA_TYP_ID, REF_DATA_NM, DESCRIP)
VALUES ('REF00004', N'Công ty cổ phần', NULL);

INSERT INTO REFERENCE_DATA_DETAIL (REF_DATA_TYP_ID, REF_DATA_NM, DESCRIP)
VALUES ('REF00004', N'Chi nhánh', NULL);

INSERT INTO REFERENCE_DATA_DETAIL (REF_DATA_TYP_ID, REF_DATA_NM, DESCRIP)
VALUES ('REF00004', N'Ngân hàng trung ương', NULL);

INSERT INTO REFERENCE_DATA_DETAIL (REF_DATA_TYP_ID, REF_DATA_NM, DESCRIP)
VALUES ('REF00004', N'Công ty TNHH ngoài NH', NULL);

INSERT INTO REFERENCE_DATA_DETAIL (REF_DATA_TYP_ID, REF_DATA_NM, DESCRIP)
VALUES ('REF00004', N'Công ty TNHH một thành viên', NULL);

INSERT INTO REFERENCE_DATA_DETAIL (REF_DATA_TYP_ID, REF_DATA_NM, DESCRIP)
VALUES ('REF00003', N'AI', N'Trí tuệ nhân tạo');

INSERT INTO REFERENCE_DATA_DETAIL (REF_DATA_TYP_ID, REF_DATA_NM, DESCRIP)
VALUES ('REF00003', N'BI', N'Quản lý báo cáo');

INSERT INTO REFERENCE_DATA_DETAIL (REF_DATA_TYP_ID, REF_DATA_NM, DESCRIP)
VALUES ('REF00003', N'CRM', N'Quản lý khách hàng');

INSERT INTO REFERENCE_DATA_DETAIL (REF_DATA_TYP_ID, REF_DATA_NM, DESCRIP)
VALUES ('REF00003', N'DG', N'Quản trị dữ liệu');

INSERT INTO REFERENCE_DATA_DETAIL (REF_DATA_TYP_ID, REF_DATA_NM, DESCRIP)
VALUES ('REF00003', N'DG & BI', N'Quản trị dữ liệu và báo cáo');

INSERT INTO REFERENCE_DATA_DETAIL (REF_DATA_TYP_ID, REF_DATA_NM, DESCRIP)
VALUES ('REF00003', N'DWH', N'Kho dữ liệu');

INSERT INTO REFERENCE_DATA_DETAIL (REF_DATA_TYP_ID, REF_DATA_NM, DESCRIP)
VALUES ('REF00003', N'HRM', N'Quản lý nhân sự');

INSERT INTO REFERENCE_DATA_DETAIL (REF_DATA_TYP_ID, REF_DATA_NM, DESCRIP)
VALUES ('REF00003', N'GW', N'Hệ thống trung gian thu thập dữ liệu');

INSERT INTO REFERENCE_DATA_DETAIL (REF_DATA_TYP_ID, REF_DATA_NM, DESCRIP)
VALUES ('REF00003', N'OTHER', N'Mã hệ thống khác');

INSERT INTO REFERENCE_DATA_DETAIL (REF_DATA_TYP_ID, REF_DATA_NM, DESCRIP)
VALUES ('REF00002', N'OLTP', N'Hệ thống xử lý giao dịch hằng ngày');

INSERT INTO REFERENCE_DATA_DETAIL (REF_DATA_TYP_ID, REF_DATA_NM, DESCRIP)
VALUES ('REF00002', N'OLAP', N'Hệ thống phân tích dữ liệu');

INSERT INTO REFERENCE_DATA_DETAIL (REF_DATA_TYP_ID, REF_DATA_NM, DESCRIP)
VALUES ('REF00002', N'OLTP & OLAP', N'Hệ thống kết hợp OLTP và OLAP');

INSERT INTO REFERENCE_DATA_DETAIL (REF_DATA_TYP_ID, REF_DATA_NM, DESCRIP)
VALUES ('REF00002', N'OTHER', N'Loại hệ thống khác');

INSERT INTO REFERENCE_DATA_DETAIL (REF_DATA_TYP_ID, REF_DATA_NM, DESCRIP)
VALUES ('REF00001', N'ERP', N'Nghiệp vụ quản trị doanh nghiệp');

INSERT INTO REFERENCE_DATA_DETAIL (REF_DATA_TYP_ID, REF_DATA_NM, DESCRIP)
VALUES ('REF00001', N'DATA', N'Nghiệp vụ thuần dữ liệu');

INSERT INTO REFERENCE_DATA_DETAIL (REF_DATA_TYP_ID, REF_DATA_NM, DESCRIP)
VALUES ('REF00001', N'BANKING', N'Nghiệp vụ tài chính ngân hàng');

INSERT INTO REFERENCE_DATA_DETAIL (REF_DATA_TYP_ID, REF_DATA_NM, DESCRIP)
VALUES ('REF00001', N'OTHER', N'Loại nghiệp vụ khác');
    
COMMIT;
```
![Image](https://github.com/user-attachments/assets/98d7f849-1b25-4bdf-ae8e-7d225231e228)

### 5.7. companies_portfolio
#### 5.7.1. CREATE TABLE
```sql
CREATE TABLE COMPANIES_PORTFOLIO (
    CO_TIN      VARCHAR2(16 CHAR) NOT NULL,
    ID_CRD      VARCHAR2(16 CHAR) NOT NULL,
    PRJ_ID      VARCHAR2(8 CHAR) NOT NULL,
    STR_DT      DATE,
    END_DT      DATE
);
```
![Image](https://github.com/user-attachments/assets/9aeb69a6-8c5b-4014-80e8-f0968bb3418e)

#### 5.7.2. INSERT INTO
```sql
INSERT INTO COMPANIES_PORTFOLIO (CO_TIN, ID_CRD, PRJ_ID, STR_DT, END_DT) 
VALUES ('0102730407', '001199456789', 'PRJ00012', TO_DATE('2025-01-01','YYYY-MM-DD'), TO_DATE('2026-02-28','YYYY-MM-DD'));

INSERT INTO COMPANIES_PORTFOLIO (CO_TIN, ID_CRD, PRJ_ID, STR_DT, END_DT) 
VALUES ('0102730407', '001199456789', 'PRJ00011', TO_DATE('2025-09-01','YYYY-MM-DD'), TO_DATE('2025-10-31','YYYY-MM-DD'));

INSERT INTO COMPANIES_PORTFOLIO (CO_TIN, ID_CRD, PRJ_ID, STR_DT, END_DT)
VALUES ('0102730407', '001199456789', 'PRJ00010', TO_DATE('2024-08-01','YYYY-MM-DD'), TO_DATE('2025-03-31','YYYY-MM-DD'));

INSERT INTO COMPANIES_PORTFOLIO (CO_TIN, ID_CRD, PRJ_ID, STR_DT, END_DT) 
VALUES ('0102730407', '001199456789', 'PRJ00009', TO_DATE('2024-05-01','YYYY-MM-DD'), TO_DATE('2024-07-31','YYYY-MM-DD'));

INSERT INTO COMPANIES_PORTFOLIO (CO_TIN, ID_CRD, PRJ_ID, STR_DT, END_DT) 
VALUES ('0102730407', '001199456789', 'PRJ00008', TO_DATE('2024-03-01','YYYY-MM-DD'), TO_DATE('2024-04-30','YYYY-MM-DD'));

INSERT INTO COMPANIES_PORTFOLIO (CO_TIN, ID_CRD, PRJ_ID, STR_DT, END_DT) 
VALUES ('0100686209-166', '001199456789', 'PRJ00007', TO_DATE('2023-08-01','YYYY-MM-DD'), TO_DATE('2023-11-30','YYYY-MM-DD'));

INSERT INTO COMPANIES_PORTFOLIO (CO_TIN, ID_CRD, PRJ_ID, STR_DT, END_DT) 
VALUES ('0100686209-166', '001199456789', 'PRJ00006', TO_DATE('2022-11-15','YYYY-MM-DD'), TO_DATE('2023-11-30','YYYY-MM-DD'));

INSERT INTO COMPANIES_PORTFOLIO (CO_TIN, ID_CRD, PRJ_ID, STR_DT, END_DT) 
VALUES ('0107307178', '001199456789', 'PRJ00005', TO_DATE('2022-07-01','YYYY-MM-DD'), TO_DATE('2022-10-31','YYYY-MM-DD'));

INSERT INTO COMPANIES_PORTFOLIO (CO_TIN, ID_CRD, PRJ_ID, STR_DT, END_DT) 
VALUES ('0100109106-520', '001199456789', 'PRJ00004', TO_DATE('2022-01-01','YYYY-MM-DD'), TO_DATE('2022-05-31','YYYY-MM-DD'));

INSERT INTO COMPANIES_PORTFOLIO (CO_TIN, ID_CRD, PRJ_ID, STR_DT, END_DT) 
VALUES ('0100109106-520', '001199456789', 'PRJ00003', TO_DATE('2021-10-01','YYYY-MM-DD'), TO_DATE('2022-05-31','YYYY-MM-DD'));

INSERT INTO COMPANIES_PORTFOLIO (CO_TIN, ID_CRD, PRJ_ID, STR_DT, END_DT) 
VALUES ('0102115419', '001199456789', 'PRJ00002', TO_DATE('2021-07-15','YYYY-MM-DD'), TO_DATE('2021-08-02','YYYY-MM-DD'));

INSERT INTO COMPANIES_PORTFOLIO (CO_TIN, ID_CRD, PRJ_ID, STR_DT, END_DT)
VALUES ('0108345031', '001199456789', 'PRJ00001', TO_DATE('2021-06-10','YYYY-MM-DD'), TO_DATE('2021-07-10','YYYY-MM-DD'));

COMMIT;
```
![Image](https://github.com/user-attachments/assets/7f4f6205-7ac0-40a7-ad34-64d45b851039)

### 5.8. companies_customers
#### 5.8.1. CREATE TABLE
```sql
CREATE TABLE COMPANIES_CUSTOMERS (
    CO_TIN      VARCHAR2(16 CHAR) NOT NULL,
    CUS_TIN     VARCHAR2(16 CHAR) NOT NULL,
    PRJ_ID      VARCHAR2(8 CHAR) NOT NULL,
    STR_DT      DATE,
    END_DT      DATE
);
```
![Image](https://github.com/user-attachments/assets/cd54b4db-db4c-41e8-9e73-1335167cd16d)

#### 5.8.2. INSERT INTO
```sql
INSERT INTO COMPANIES_CUSTOMERS (CO_TIN, CUS_TIN, PRJ_ID, STR_DT, END_DT) 
VALUES ('0102730407', '0105281799', 'PRJ00012', TO_DATE('2024-01-01','YYYY-MM-DD'), TO_DATE('2026-12-31','YYYY-MM-DD'));

INSERT INTO COMPANIES_CUSTOMERS (CO_TIN, CUS_TIN, PRJ_ID, STR_DT, END_DT) 
VALUES ('0102730407', '0105281799', 'PRJ00011', TO_DATE('2024-01-01','YYYY-MM-DD'), TO_DATE('2026-12-31','YYYY-MM-DD'));

INSERT INTO COMPANIES_CUSTOMERS (CO_TIN, CUS_TIN, PRJ_ID, STR_DT, END_DT) 
VALUES ('0102730407', '0100930778', 'PRJ00010', TO_DATE('2023-01-01','YYYY-MM-DD'), TO_DATE('2026-12-31','YYYY-MM-DD'));

INSERT INTO COMPANIES_CUSTOMERS (CO_TIN, CUS_TIN, PRJ_ID, STR_DT, END_DT) 
VALUES ('0102730407', '0105281799', 'PRJ00009', TO_DATE('2024-01-01','YYYY-MM-DD'), TO_DATE('2024-07-31','YYYY-MM-DD'));

COMMIT;
```
![Image](https://github.com/user-attachments/assets/f7571f51-2676-4295-bd91-a3dbdf706bda)

Chú ý: Khi tạo bảng như này sẽ còn rất nhiều trường hợp có thể Insert dữ liệu sai, nên sẽ có phần *Data Quality* - nằm trong *Data Governance* để kiểm soát được các thông tin này.

# 6. Sau chuẩn hóa
## 6.1. SELECT Oracle
```sql
ALTER SESSION SET NLS_DATE_FORMAT = 'YYYY-MM-DD'; --Chuyển định dạng DD-MON-YY thành YYYY-MM-DD
SELECT
    T2.FUL_NM AS FULL_NAME,
    EXTRACT(YEAR FROM T1.END_DT) AS TIMELINE,
    T3.CO AS COMPANY,
    T4.PRJ_CD AS PROJECT,
    T6.CO AS CUSTOMER,
    T7.REF_DATA_NM AS SYSTEM,
    T8.REF_DATA_NM AS SYSTEM_TYPE,
    T9.REF_DATA_NM AS BUSINESS,
    T1.STR_DT AS START_DATE,
    T1.END_DT AS END_DATE
FROM COMPANIES_PORTFOLIO T1
LEFT JOIN PORTFOLIO T2 ON T1.ID_CRD = T2.ID_CRD
LEFT JOIN COMPANIES T3 ON T1.CO_TIN = T3.CO_TIN
LEFT JOIN PROJECTS T4 ON T1.PRJ_ID = T4.PRJ_ID
LEFT JOIN COMPANIES_CUSTOMERS T5 ON T1.CO_TIN = T5.CO_TIN AND T1.PRJ_ID = T5.PRJ_ID
LEFT JOIN CUSTOMERS T6 ON T5.CUS_TIN = T6.CUS_TIN
LEFT JOIN REFERENCE_DATA_DETAIL T7 ON T4.SYS_CD = T7.REF_DATA_ID
LEFT JOIN REFERENCE_DATA_DETAIL T8 ON T4.SYS_TYP = T8.REF_DATA_ID
LEFT JOIN REFERENCE_DATA_DETAIL T9 ON T4.BIZ_TYP = T9.REF_DATA_ID
ORDER BY TIMELINE DESC, START_DATE DESC, END_DATE DESC;
```
![Image](https://github.com/user-attachments/assets/69afc25d-3a52-4997-a4d4-a5b93d4a1251)

![Image](https://github.com/user-attachments/assets/55620042-39ae-480f-ac97-f03948c6c213)

## 6.2. SELECT PostgreSQL
```sql
SELECT
    T2.FUL_NM AS FULL_NAME,
    EXTRACT(YEAR FROM T1.END_DT) AS TIMELINE,
    T3.CO AS COMPANY,
    T4.PRJ_CD AS PROJECT,
    T6.CO AS CUSTOMER,
    T7.REF_DATA_NM AS SYSTEM,
    T8.REF_DATA_NM AS SYSTEM_TYPE,
    T9.REF_DATA_NM AS BUSINESS,
    T1.STR_DT AS START_DATE,
    T1.END_DT AS END_DATE
FROM COMPANIES_PORTFOLIO T1
LEFT JOIN PORTFOLIO T2 ON T1.ID_CRD = T2.ID_CRD
LEFT JOIN COMPANIES T3 ON T1.CO_TIN = T3.CO_TIN
LEFT JOIN PROJECTS T4 ON T1.PRJ_ID = T4.PRJ_ID
LEFT JOIN COMPANIES_CUSTOMERS T5 ON T1.CO_TIN = T5.CO_TIN AND T1.PRJ_ID = T5.PRJ_ID
LEFT JOIN CUSTOMERS T6 ON T5.CUS_TIN = T6.CUS_TIN
LEFT JOIN REFERENCE_DATA_DETAIL T7 ON T4.SYS_CD = T7.REF_DATA_ID
LEFT JOIN REFERENCE_DATA_DETAIL T8 ON T4.SYS_TYP = T8.REF_DATA_ID
LEFT JOIN REFERENCE_DATA_DETAIL T9 ON T4.BIZ_TYP = T9.REF_DATA_ID
ORDER BY TIMELINE DESC, START_DATE DESC, END_DATE DESC;
```

## 6.3. SELECT MySQL
```sql
SELECT
    T2.FUL_NM AS FULL_NAME,
    EXTRACT(YEAR FROM T1.END_DT) AS TIMELINE,
    T3.CO AS COMPANY,
    T4.PRJ_CD AS PROJECT,
    T6.CO AS CUSTOMER,
    T7.REF_DATA_NM AS SYSTEM,
    T8.REF_DATA_NM AS SYSTEM_TYPE,
    T9.REF_DATA_NM AS BUSINESS,
    T1.STR_DT AS START_DATE,
    T1.END_DT AS END_DATE
FROM COMPANIES_PORTFOLIO T1
LEFT JOIN PORTFOLIO T2 ON T1.ID_CRD = T2.ID_CRD
LEFT JOIN COMPANIES T3 ON T1.CO_TIN = T3.CO_TIN
LEFT JOIN PROJECTS T4 ON T1.PRJ_ID = T4.PRJ_ID
LEFT JOIN COMPANIES_CUSTOMERS T5 ON T1.CO_TIN = T5.CO_TIN AND T1.PRJ_ID = T5.PRJ_ID
LEFT JOIN CUSTOMERS T6 ON T5.CUS_TIN = T6.CUS_TIN
LEFT JOIN REFERENCE_DATA_DETAIL T7 ON T4.SYS_CD = T7.REF_DATA_ID
LEFT JOIN REFERENCE_DATA_DETAIL T8 ON T4.SYS_TYP = T8.REF_DATA_ID
LEFT JOIN REFERENCE_DATA_DETAIL T9 ON T4.BIZ_TYP = T9.REF_DATA_ID
ORDER BY TIMELINE DESC, START_DATE DESC, END_DATE DESC;
```

## 6.4. SELECT MS SQL Server
```sql
SELECT
    T2.FUL_NM AS FULL_NAME,
    YEAR(T1.END_DT) AS TIMELINE,
    T3.CO AS COMPANY,
    T4.PRJ_CD AS PROJECT,
    T6.CO AS CUSTOMER,
    T7.REF_DATA_NM AS SYSTEM,
    T8.REF_DATA_NM AS SYSTEM_TYPE,
    T9.REF_DATA_NM AS BUSINESS,
    T1.STR_DT AS START_DATE,
    T1.END_DT AS END_DATE
FROM COMPANIES_PORTFOLIO T1
LEFT JOIN PORTFOLIO T2 ON T1.ID_CRD = T2.ID_CRD
LEFT JOIN COMPANIES T3 ON T1.CO_TIN = T3.CO_TIN
LEFT JOIN PROJECTS T4 ON T1.PRJ_ID = T4.PRJ_ID
LEFT JOIN COMPANIES_CUSTOMERS T5 ON T1.CO_TIN = T5.CO_TIN AND T1.PRJ_ID = T5.PRJ_ID
LEFT JOIN CUSTOMERS T6 ON T5.CUS_TIN = T6.CUS_TIN
LEFT JOIN REFERENCE_DATA_DETAIL T7 ON T4.SYS_CD = T7.REF_DATA_ID
LEFT JOIN REFERENCE_DATA_DETAIL T8 ON T4.SYS_TYP = T8.REF_DATA_ID
LEFT JOIN REFERENCE_DATA_DETAIL T9 ON T4.BIZ_TYP = T9.REF_DATA_ID
ORDER BY TIMELINE DESC, START_DATE DESC, END_DATE DESC;
```

# PHỤ LỤC
## 1. Data Governance

![Image](https://github.com/user-attachments/assets/910f37ff-2877-4b3c-b1bf-08c33d6ffa07)

### 1.1. Data Modeling & Design
#### 1.1.1. Data Model Components
##### 1.1.1.1. Foreign Key
Data Model Components - Relationship - Foreign Key
> A foreign key is used in physical and sometimes logical relational data modeling schemes to represent a relationship. A foreign key may be created implicitly when a relationship is defined between two entities, depending on the database technology or data modeling tool, and whether the two entities involved have mutual dependencies.

> Khóa ngoại (Foreign Key) được sử dụng trong các mô hình dữ liệu quan hệ vật lý và đôi khi cả mô hình logic để biểu diễn một mối quan hệ. Foreign Key có thể được tạo một cách ngầm định khi một mối quan hệ được xác định giữa hai thực thể, tùy thuộc vào công nghệ cơ sở dữ liệu hoặc công cụ mô hình hóa dữ liệu, cũng như việc hai thực thể liên quan có phụ thuộc lẫn nhau hay không.

- Gồm 1 hoặc nhiều thuộc tính.
- Tham chiếu đến Primary Key của thực thể khác nhằm thiết lập quan hệ và đảm bảo toàn vẹn tham chiếu.

**Ví dụ** 

`portfolio`

| STT | THUỘC TÍNH | MÔ TẢ | NULL? | FOREIGN KEY | GHI CHÚ |
| ---: | :--- | :--- | :--- | :---: | :--- |
| 0 | ID | Mã định danh tự động | N || Surrogate Key |
| 1 | ID_CRD | Căn cước | N || Primary Key |
| 2 | FUL_NM | Họ và Tên | N |||
| 3 | DOB | Ngày sinh | N |||
| 4 | PHN_NUM | Số điện thoại | N |||
| 5 | EMAIL | Email | N |||
| 6 | ADDR | Địa chỉ | N |||

`companies`

| STT | THUỘC TÍNH | MÔ TẢ | NULL? | FOREIGN KEY | GHI CHÚ |
| ---: | :--- | :--- | :--- | :---: | :--- |
| 0 | ID | Mã định danh tự động | N || Surrogate Key |
| 1 | CO_TIN | Mã số thuế công ty | N || Primary Key |
| 2 | CO | Tên viết tắt | N |||
| 3 | VIE_NM | Tên tiếng Việt | N |||
| 4 | ENG_NM | Tên quốc tế | N |||
| 5 | LEGAL_ENTI_TYP | Loại hình pháp lý | N | :white_check_mark: | Foreign Key |
| 6 | PAR_CO | Công ty mẹ | Y | :white_check_mark: | Foreign Key |
| 7 | ISSU_DT | Ngày cấp | N |||
| 8 | STS | Tình trạng | N |||
| 9 | HO_ADDR | Địa chỉ trụ sở | N |||
| 10 | MN_BIZ_LN | Ngành nghề KD chính | N |||

`companies_customers`

| STT | THUỘC TÍNH | MÔ TẢ | NULL? | FOREIGN KEY | GHI CHÚ |
| ---: | :--- | :--- | :--- | :---: | :--- |
| 0 | ID | Mã định danh tự động | N || Surrogate Key |
| 1 | CO_TIN | Mã số thuế công ty | N | :white_check_mark: | Compound Key/Composite Key |
| 2 | CUS_TIN | Mã số thuế khách hàng | N | :white_check_mark: | Compound Key/Composite Key |
| 3 | PRJ_ID | Mã định danh dự án | N | :white_check_mark: | Compound Key/Composite Key |
| 4 | STR_DT | Ngày bắt đầu | Y |||
| 5 | END_DT | Ngày kết thúc | Y |||

##### 1.1.1.2. Simple Key
Data Model Components - Attribute - Identifiers - Construction-type Keys - Simple Key.

> A simple key is one attribute that uniquely identifies an entity instance.

> Khóa đơn (Simple Key) là một thuộc tính dùng để xác định duy nhất một thể hiện của thực thể.

- Gồm 1 thuộc tính.
- Dùng để xác định duy nhất 1 thể hiện của thực thể.

**Ví dụ** 

`portfolio`

| STT | THUỘC TÍNH | MÔ TẢ | NULL? | SIMPLE KEY | GHI CHÚ |
| ---: | :--- | :--- | :--- | :---: | :--- |
| 0 | ID | Mã định danh tự động | N | :white_check_mark: | Surrogate Key |
| 1 | ID_CRD | Căn cước | N | :white_check_mark: | Primary Key |
| 2 | FUL_NM | Họ và Tên | N |||
| 3 | DOB | Ngày sinh | N |||
| 4 | PHN_NUM | Số điện thoại | N |||
| 5 | EMAIL | Email | N |||
| 6 | ADDR | Địa chỉ | N |||

`companies`

| STT | THUỘC TÍNH | MÔ TẢ | NULL? | SIMPLE KEY | GHI CHÚ |
| ---: | :--- | :--- | :--- | :---: | :--- |
| 0 | ID | Mã định danh tự động | N | :white_check_mark: | Surrogate Key |
| 1 | CO_TIN | Mã số thuế công ty | N | :white_check_mark: | Primary Key |
| 2 | CO | Tên viết tắt | N |||
| 3 | VIE_NM | Tên tiếng Việt | N |||
| 4 | ENG_NM | Tên quốc tế | N |||
| 5 | LEGAL_ENTI_TYP | Loại hình pháp lý | N || Foreign Key |
| 6 | PAR_CO | Công ty mẹ | Y || Foreign Key |
| 7 | ISSU_DT | Ngày cấp | N |||
| 8 | STS | Tình trạng | N |||
| 9 | HO_ADDR | Địa chỉ trụ sở | N |||
| 10 | MN_BIZ_LN | Ngành nghề KD chính | N |||

`companies_customers`

| STT | THUỘC TÍNH | MÔ TẢ | NULL? | SIMPLE KEY | GHI CHÚ |
| ---: | :--- | :--- | :--- | :---: | :--- |
| 0 | ID | Mã định danh tự động | N | :white_check_mark: | Surrogate Key |
| 1 | CO_TIN | Mã số thuế công ty | N || Compound Key/Composite Key |
| 2 | CUS_TIN | Mã số thuế khách hàng | N || Compound Key/Composite Key |
| 3 | PRJ_ID | Mã định danh dự án | N || Compound Key/Composite Key |
| 4 | STR_DT | Ngày bắt đầu | Y |||
| 5 | END_DT | Ngày kết thúc | Y |||

##### 1.1.1.3. Surrogate Key
Data Model Components - Attribute - Identifiers - Construction-type Keys - Surrogate Key.

> A surrogate key is also an example of a simple key. A surrogate key is a unique identifier for a table. Often a counter and always system-generated without intelligence, a surrogate key is an integer whose meaning is unrelated to its face value. (In other words, a Month Identifier of 1 cannot be assumed to represent January.) Surrogate keys serve technical functions and should not be visible to end users of a database. They remain behind the scenes to help maintain uniqueness, allow for more efficient navigation across structures, and facilitate integration across applications.

> Khóa thay thế (Surrogate Key) cũng là một ví dụ của Simple Key. Surrogate Key là một định danh duy nhất cho một bảng; thường là một bộ đếm và luôn do hệ thống sinh ra, không mang ý nghĩa nghiệp vụ, Surrogate Key là một số nguyên mà ý nghĩa của nó không liên quan đến giá trị hiển thị bên ngoài (nói cách khác, một mã định danh Tháng có giá trị là 1 không thể mặc định hiểu là tháng Một). Surrogate Key phục vụ các chức năng kỹ thuật và không nên hiển thị cho người dùng cuối của cơ sở dữ liệu; chúng hoạt động phía sau hậu trường để giúp duy trì tính duy nhất, cho phép điều hướng hiệu quả hơn giữa các cấu trúc và hỗ trợ việc tích hợp giữa các ứng dụng.

- Gồm 1 thuộc tính.
- Dùng để xác định duy nhất 1 thể hiện của thực thể.
- Hệ thống tự động sinh ra.

**Ví dụ** 

`portfolio`

| STT | THUỘC TÍNH | MÔ TẢ | NULL? | SURROGATE KEY | GHI CHÚ |
| ---: | :--- | :--- | :--- | :---: | :--- |
| 0 | ID | Mã định danh tự động | N | :white_check_mark: | Surrogate Key |
| 1 | ID_CRD | Căn cước | N || Primary Key |
| 2 | FUL_NM | Họ và Tên | N |||
| 3 | DOB | Ngày sinh | N |||
| 4 | PHN_NUM | Số điện thoại | N |||
| 5 | EMAIL | Email | N |||
| 6 | ADDR | Địa chỉ | N |||

`companies`

| STT | THUỘC TÍNH | MÔ TẢ | NULL? | SURROGATE KEY | GHI CHÚ |
| ---: | :--- | :--- | :--- | :---: | :--- |
| 0 | ID | Mã định danh tự động | N | :white_check_mark: | Surrogate Key |
| 1 | CO_TIN | Mã số thuế công ty | N || Primary Key |
| 2 | CO | Tên viết tắt | N |||
| 3 | VIE_NM | Tên tiếng Việt | N |||
| 4 | ENG_NM | Tên quốc tế | N |||
| 5 | LEGAL_ENTI_TYP | Loại hình pháp lý | N || Foreign Key |
| 6 | PAR_CO | Công ty mẹ | Y || Foreign Key |
| 7 | ISSU_DT | Ngày cấp | N |||
| 8 | STS | Tình trạng | N |||
| 9 | HO_ADDR | Địa chỉ trụ sở | N |||
| 10 | MN_BIZ_LN | Ngành nghề KD chính | N |||

`companies_customers`

| STT | THUỘC TÍNH | MÔ TẢ | NULL? | SURROGATE KEY | GHI CHÚ |
| ---: | :--- | :--- | :--- | :---: | :--- |
| 0 | ID | Mã định danh tự động | N | :white_check_mark: | Surrogate Key |
| 1 | CO_TIN | Mã số thuế công ty | N || Compound Key/Composite Key |
| 2 | CUS_TIN | Mã số thuế khách hàng | N || Compound Key/Composite Key |
| 3 | PRJ_ID | Mã định danh dự án | N || Compound Key/Composite Key |
| 4 | STR_DT | Ngày bắt đầu | Y |||
| 5 | END_DT | Ngày kết thúc | Y |||

##### 1.1.1.4. Compound Key
Data Model Components - Attribute - Identifiers - Construction-type Keys - Compound Key.

> A compound key is a set of two or more attributes that together uniquely identify an entity instance.

> Khóa ghép (Compound Key) là một tập hợp gồm hai hoặc nhiều thuộc tính mà khi kết hợp lại sẽ xác định duy nhất một thể hiện của thực thể.

- Gồm nhiều thuộc tính.
- Dùng để xác định duy nhất 1 thể hiện của thực thể.

**Ví dụ** 

`portfolio`

| STT | THUỘC TÍNH | MÔ TẢ | NULL? | COMPOUND KEY | GHI CHÚ |
| ---: | :--- | :--- | :--- | :---: | :--- |
| 0 | ID | Mã định danh tự động | N || Surrogate Key |
| 1 | ID_CRD | Căn cước | N || Primary Key |
| 2 | FUL_NM | Họ và Tên | N |||
| 3 | DOB | Ngày sinh | N |||
| 4 | PHN_NUM | Số điện thoại | N |||
| 5 | EMAIL | Email | N |||
| 6 | ADDR | Địa chỉ | N |||

`companies`

| STT | THUỘC TÍNH | MÔ TẢ | NULL? | COMPOUND KEY | GHI CHÚ |
| ---: | :--- | :--- | :--- | :---: | :--- |
| 0 | ID | Mã định danh tự động | N || Surrogate Key |
| 1 | CO_TIN | Mã số thuế công ty | N || Primary Key |
| 2 | CO | Tên viết tắt | N |||
| 3 | VIE_NM | Tên tiếng Việt | N |||
| 4 | ENG_NM | Tên quốc tế | N |||
| 5 | LEGAL_ENTI_TYP | Loại hình pháp lý | N || Foreign Key |
| 6 | PAR_CO | Công ty mẹ | Y || Foreign Key |
| 7 | ISSU_DT | Ngày cấp | N |||
| 8 | STS | Tình trạng | N |||
| 9 | HO_ADDR | Địa chỉ trụ sở | N |||
| 10 | MN_BIZ_LN | Ngành nghề KD chính | N |||

`companies_customers`

| STT | THUỘC TÍNH | MÔ TẢ | NULL? | COMPOUND KEY | GHI CHÚ |
| ---: | :--- | :--- | :--- | :---: | :--- |
| 0 | ID | Mã định danh tự động | N || Surrogate Key |
| 1 | CO_TIN | Mã số thuế công ty | N | :white_check_mark: | Compound Key/Composite Key |
| 2 | CUS_TIN | Mã số thuế khách hàng | N | :white_check_mark: | Compound Key/Composite Key |
| 3 | PRJ_ID | Mã định danh dự án | N | :white_check_mark: | Compound Key/Composite Key |
| 4 | STR_DT | Ngày bắt đầu | Y |||
| 5 | END_DT | Ngày kết thúc | Y |||

##### 1.1.1.5. Composite Key
Data Model Components - Attribute - Identifiers - Construction-type Keys - Composite Key.

> A composite key contains one compound key and at least one other simple or compound key or non-key attribute.

> Khóa tổng hợp (Composite Key) bao gồm một Compound Key và ít nhất một Simple Key hoặc Compound Key khác, hoặc một thuộc tính không phải khóa.

- Gồm nhiều thuộc tính.
- Composite Key = Compound Key + Simple Key/Compound Key/Non-Key Attribute.
- Dùng để xác định duy nhất 1 thể hiện của thực thể.

**Ví dụ** 

`portfolio`

| STT | THUỘC TÍNH | MÔ TẢ | NULL? | COMPOSITE KEY | GHI CHÚ |
| ---: | :--- | :--- | :--- | :---: | :--- |
| 0 | ID | Mã định danh tự động | N || Surrogate Key |
| 1 | ID_CRD | Căn cước | N || Primary Key |
| 2 | FUL_NM | Họ và Tên | N |||
| 3 | DOB | Ngày sinh | N |||
| 4 | PHN_NUM | Số điện thoại | N |||
| 5 | EMAIL | Email | N |||
| 6 | ADDR | Địa chỉ | N |||

`companies`

| STT | THUỘC TÍNH | MÔ TẢ | NULL? | COMPOSITE KEY | GHI CHÚ |
| ---: | :--- | :--- | :--- | :---: | :--- |
| 0 | ID | Mã định danh tự động | N || Surrogate Key |
| 1 | CO_TIN | Mã số thuế công ty | N || Primary Key |
| 2 | CO | Tên viết tắt | N |||
| 3 | VIE_NM | Tên tiếng Việt | N |||
| 4 | ENG_NM | Tên quốc tế | N |||
| 5 | LEGAL_ENTI_TYP | Loại hình pháp lý | N || Foreign Key |
| 6 | PAR_CO | Công ty mẹ | Y || Foreign Key |
| 7 | ISSU_DT | Ngày cấp | N |||
| 8 | STS | Tình trạng | N |||
| 9 | HO_ADDR | Địa chỉ trụ sở | N |||
| 10 | MN_BIZ_LN | Ngành nghề KD chính | N |||

`companies_customers`

| STT | THUỘC TÍNH | MÔ TẢ | NULL? | COMPOSITE KEY | GHI CHÚ |
| ---: | :--- | :--- | :--- | :---: | :--- |
| 0 | ID | Mã định danh tự động | N || Surrogate Key |
| 1 | CO_TIN | Mã số thuế công ty | N | :white_check_mark: | Compound Key/Composite Key |
| 2 | CUS_TIN | Mã số thuế khách hàng | N | :white_check_mark: | Compound Key/Composite Key |
| 3 | PRJ_ID | Mã định danh dự án | N | :white_check_mark: | Compound Key/Composite Key |
| 4 | STR_DT | Ngày bắt đầu | Y |||
| 5 | END_DT | Ngày kết thúc | Y |||

##### 1.1.1.6. Candidate Key
Data Model Components - Attribute - Identifiers - Function-type Keys - Candidate Key.

> A super key is any set of attributes that uniquely identify an entity instance.

> Siêu khóa (Super Key) là bất kỳ tập hợp thuộc tính nào có thể xác định duy nhất một thể hiện của thực thể.

> A candidate key is a minimal set of one or more attributes (i.e., a simple or compound key) that identifies the entity instance to which it belongs. Minimal means that no subset of the candidate key uniquely identifies the entity instance. An entity may have multiple candidate keys. Candidate keys can be business keys (sometimes called natural keys). A business key is one or more attributes that a business professional would use to retrieve a single entity instance. Business keys and surrogate keys are mutually exclusive.

> Khóa ứng viên (Candidate Key) là một tập tối thiểu gồm một hoặc nhiều thuộc tính (tức là Simple Key hoặc Compound Key) dùng để xác định thể hiện của thực thể mà nó thuộc về; tối thiểu nghĩa là không có tập con nào của Candidate Key vẫn có thể xác định duy nhất thể hiện của thực thể. Một thực thể có thể có nhiều Candidate Key. Candidate Key có thể là khóa nghiệp vụ - Business Key (đôi khi còn gọi là khóa tự nhiên - Natural Key). Business Key là một hoặc nhiều thuộc tính mà người làm nghiệp vụ sẽ sử dụng để truy xuất một thể hiện thực thể duy nhất. Business Key và Surrogate Key là hai khái niệm loại trừ lẫn nhau.

- Gồm 1 hoặc nhiều thuộc tính (đây chính là danh sách thuộc tính để chọn ra Primary Key).
- Dùng để xác định duy nhất 1 thể hiện của thực thể.
- Hệ thống không sinh ra, nên Candidate Key còn được gọi là Business Key hoặc Natural Key.

**Ví dụ** 

`portfolio`

| STT | THUỘC TÍNH | MÔ TẢ | NULL? | CANDIDATE KEY | GHI CHÚ |
| ---: | :--- | :--- | :--- | :---: | :--- |
| 0 | ID | Mã định danh tự động | N || Surrogate Key |
| 1 | ID_CRD | Căn cước | N | :white_check_mark: | Primary Key |
| 2 | FUL_NM | Họ và Tên | N |||
| 3 | DOB | Ngày sinh | N |||
| 4 | PHN_NUM | Số điện thoại | N |||
| 5 | EMAIL | Email | N |||
| 6 | ADDR | Địa chỉ | N |||

`companies`

| STT | THUỘC TÍNH | MÔ TẢ | NULL? | CANDIDATE KEY | GHI CHÚ |
| ---: | :--- | :--- | :--- | :---: | :--- |
| 0 | ID | Mã định danh tự động | N || Surrogate Key |
| 1 | CO_TIN | Mã số thuế công ty | N | :white_check_mark: | Primary Key |
| 2 | CO | Tên viết tắt | N | :white_check_mark: ||
| 3 | VIE_NM | Tên tiếng Việt | N | :white_check_mark: ||
| 4 | ENG_NM | Tên quốc tế | N | :white_check_mark: ||
| 5 | LEGAL_ENTI_TYP | Loại hình pháp lý | N || Foreign Key |
| 6 | PAR_CO | Công ty mẹ | Y || Foreign Key |
| 7 | ISSU_DT | Ngày cấp | N |||
| 8 | STS | Tình trạng | N |||
| 9 | HO_ADDR | Địa chỉ trụ sở | N |||
| 10 | MN_BIZ_LN | Ngành nghề KD chính | N |||

`companies_customers`

| STT | THUỘC TÍNH | MÔ TẢ | NULL? | CANDIDATE KEY | GHI CHÚ |
| ---: | :--- | :--- | :--- | :---: | :--- |
| 0 | ID | Mã định danh tự động | N || Surrogate Key |
| 1 | CO_TIN | Mã số thuế công ty | N || Compound Key/Composite Key |
| 2 | CUS_TIN | Mã số thuế khách hàng | N || Compound Key/Composite Key |
| 3 | PRJ_ID | Mã định danh dự án | N || Compound Key/Composite Key |
| 4 | STR_DT | Ngày bắt đầu | Y |||
| 5 | END_DT | Ngày kết thúc | Y |||

##### 1.1.1.7. Primary Key
Data Model Components - Attribute - Identifiers - Function-type Keys - Primary Key.

> A primary key is the candidate key that is chosen to be the unique identifier for an entity. Even though an entity may contain more than one candidate key, only one candidate key can serve as the primary key for an entity.

> Khóa chính (Primary Key) là Candidate Key được chọn làm định danh duy nhất cho một thực thể. Mặc dù một thực thể có thể có nhiều Candidate Key, nhưng chỉ một Candidate Key được dùng làm Primary Key cho thực thể đó.

- Gồm 1 thuộc tính được chọn từ danh sách Candidate Key.
- Dùng để xác định duy nhất 1 thể hiện của thực thể.

**Ví dụ** 

`portfolio`

| STT | THUỘC TÍNH | MÔ TẢ | NULL? | PRIMARY KEY | GHI CHÚ |
| ---: | :--- | :--- | :--- | :---: | :--- |
| 0 | ID | Mã định danh tự động | N || Surrogate Key |
| 1 | ID_CRD | Căn cước | N | :white_check_mark: | Primary Key |
| 2 | FUL_NM | Họ và Tên | N |||
| 3 | DOB | Ngày sinh | N |||
| 4 | PHN_NUM | Số điện thoại | N |||
| 5 | EMAIL | Email | N |||
| 6 | ADDR | Địa chỉ | N |||

`companies`

| STT | THUỘC TÍNH | MÔ TẢ | NULL? | PRIMARY KEY | GHI CHÚ |
| ---: | :--- | :--- | :--- | :---: | :--- |
| 0 | ID | Mã định danh tự động | N || Surrogate Key |
| 1 | CO_TIN | Mã số thuế công ty | N | :white_check_mark: | Primary Key |
| 2 | CO | Tên viết tắt | N |||
| 3 | VIE_NM | Tên tiếng Việt | N |||
| 4 | ENG_NM | Tên quốc tế | N |||
| 5 | LEGAL_ENTI_TYP | Loại hình pháp lý | N || Foreign Key |
| 6 | PAR_CO | Công ty mẹ | Y || Foreign Key |
| 7 | ISSU_DT | Ngày cấp | N |||
| 8 | STS | Tình trạng | N |||
| 9 | HO_ADDR | Địa chỉ trụ sở | N |||
| 10 | MN_BIZ_LN | Ngành nghề KD chính | N |||

`companies_customers`

| STT | THUỘC TÍNH | MÔ TẢ | NULL? | PRIMARY KEY | GHI CHÚ |
| ---: | :--- | :--- | :--- | :---: | :--- |
| 0 | ID | Mã định danh tự động | N || Surrogate Key |
| 1 | CO_TIN | Mã số thuế công ty | N || Compound Key/Composite Key |
| 2 | CUS_TIN | Mã số thuế khách hàng | N || Compound Key/Composite Key |
| 3 | PRJ_ID | Mã định danh dự án | N || Compound Key/Composite Key |
| 4 | STR_DT | Ngày bắt đầu | Y |||
| 5 | END_DT | Ngày kết thúc | Y |||

##### 1.1.1.8. Alternate Key
Data Model Components - Attribute - Identifiers - Function-type Keys - Alternate Key.

> An alternate key is a candidate key that although unique, was not chosen as the primary key. An alternate key can still be used to find specific entity instances. Often the primary key is a surrogate key and the alternate keys are business keys.

> Khóa thay thế (Alternate Key) là một Candidate Key tuy vẫn đảm bảo tính duy nhất nhưng không được chọn làm Primary Key. Alternate Key vẫn có thể được sử dụng để tìm kiếm các thể hiện thực thể cụ thể. Thông thường, Primary Key là Surrogate Key và các Alternate Key còn lại là các Business Key.

- Gồm 1 hoặc nhiều thuộc tính trong danh sách Candidate Key.
- Đảm bảo xác định duy nhất 1 thể hiện của thực thể nhưng không được chọn làm Primary Key.

**Ví dụ** 

`portfolio`

| STT | THUỘC TÍNH | MÔ TẢ | NULL? | ALTERNATE KEY | GHI CHÚ |
| ---: | :--- | :--- | :--- | :---: | :--- |
| 0 | ID | Mã định danh tự động | N || Surrogate Key |
| 1 | ID_CRD | Căn cước | N || Primary Key |
| 2 | FUL_NM | Họ và Tên | N |||
| 3 | DOB | Ngày sinh | N |||
| 4 | PHN_NUM | Số điện thoại | N |||
| 5 | EMAIL | Email | N |||
| 6 | ADDR | Địa chỉ | N |||

`companies`

| STT | THUỘC TÍNH | MÔ TẢ | NULL? | ALTERNATE KEY | GHI CHÚ |
| ---: | :--- | :--- | :--- | :---: | :--- |
| 0 | ID | Mã định danh tự động | N || Surrogate Key |
| 1 | CO_TIN | Mã số thuế công ty | N || Primary Key |
| 2 | CO | Tên viết tắt | N | :white_check_mark: ||
| 3 | VIE_NM | Tên tiếng Việt | N | :white_check_mark: ||
| 4 | ENG_NM | Tên quốc tế | N | :white_check_mark: ||
| 5 | LEGAL_ENTI_TYP | Loại hình pháp lý | N || Foreign Key |
| 6 | PAR_CO | Công ty mẹ | Y || Foreign Key |
| 7 | ISSU_DT | Ngày cấp | N |||
| 8 | STS | Tình trạng | N |||
| 9 | HO_ADDR | Địa chỉ trụ sở | N |||
| 10 | MN_BIZ_LN | Ngành nghề KD chính | N |||

`companies_customers`

| STT | THUỘC TÍNH | MÔ TẢ | NULL? | ALTERNATE KEY | GHI CHÚ |
| ---: | :--- | :--- | :--- | :---: | :--- |
| 0 | ID | Mã định danh tự động | N || Surrogate Key |
| 1 | CO_TIN | Mã số thuế công ty | N || Compound Key/Composite Key |
| 2 | CUS_TIN | Mã số thuế khách hàng | N || Compound Key/Composite Key |
| 3 | PRJ_ID | Mã định danh dự án | N || Compound Key/Composite Key |
| 4 | STR_DT | Ngày bắt đầu | Y |||
| 5 | END_DT | Ngày kết thúc | Y |||

#### 1.1.2. Normalization
> Normalization is the process of applying rules in order to organize business complexity into stable data structures. The basic goal of normalization is to keep each attribute in only one place to eliminate redundancy and the inconsistencies that can result from redundancy. The process requires a deep understanding of each attribute and each attribute’s relationship to its primary key.

Chuẩn hóa (Normalization) là quá trình áp dụng các quy tắc nhằm tổ chức sự phức tạp của nghiệp vụ thành các cấu trúc dữ liệu ổn định. Mục tiêu cơ bản của chuẩn hóa là đảm bảo mỗi thuộc tính chỉ tồn tại ở một nơi duy nhất, nhằm loại bỏ dư thừa dữ liệu và những mâu thuẫn có thể phát sinh do dư thừa. Quá trình này đòi hỏi sự hiểu biết sâu sắc về từng thuộc tính và mối quan hệ của mỗi thuộc tính với khóa chính của nó.

> Normalization rules sort attributes according to primary and foreign keys. Normalization rules sort into levels, with each level applying granularity and specificity in search of the correct primary and foreign keys. Each level comprises a separate normal form, and each successive level does not need to include previous levels.

Các quy tắc chuẩn hóa sắp xếp các thuộc tính dựa trên khóa chính (Primary Key) và khóa ngoại (Foreign Key). Các quy tắc chuẩn hóa được chia thành nhiều mức, trong đó mỗi mức áp dụng độ chi tiết và tính đặc thù cao hơn để xác định đúng khóa chính và khóa ngoại. Mỗi mức tương ứng với một dạng chuẩn (normal form) riêng biệt, và mỗi mức tiếp theo không nhất thiết phải bao gồm đầy đủ các mức trước đó.

> The term normalized model usually means the data is in 3NF. Situations requiring BCNF, 4NF, and 5NF occur rarely.

Thuật ngữ mô hình đã chuẩn hóa thường được hiểu là dữ liệu ở dạng chuẩn 3NF. Các tình huống cần áp dụng BCNF, 4NF và 5NF hiếm khi xảy ra.

##### 1.1.2.1. 1NF
> First normal form (1NF): Ensures each entity has a valid primary key, and every attribute depends on the primary key; removes repeating groups, and ensures each attribute is atomic (not multi-valued). 1NF includes the resolution of many-to-many relationships with an additional entity often called anassociative entity.

> Đảm bảo mỗi thực thể có khóa chính hợp lệ, và mọi thuộc tính đều phụ thuộc vào khóa chính; loại bỏ các nhóm lặp, đồng thời đảm bảo mỗi thuộc tính là nguyên tử (không đa trị). 1NF cũng bao gồm việc giải quyết các mối quan hệ nhiều–nhiều (many-to-many) bằng cách bổ sung một thực thể liên kết (thường gọi là associative entity).

- First Normal Form là chuẩn 1NF.
- Mỗi ô chỉ chứa một giá trị duy nhất.
- Tự kết luận: Chuẩn này là 1 ô có 1 giá trị, nếu một ô nhiều giá trị thì tách bảng.

###### 1.1.2.1.1. Ví dụ

`reference_data_type`

| NO | REF_DATA_TYP_ID | REF_DATA_TYP_NM | REF_DATA_NM | DESCRIP |
| ---: | :--- | :--- | :--- | :--- |
||🗝️||||
| 1 | REF00001 | Business Type | ERP, DATA, BANKING | Loại nghiệp vụ |
| 2 | REF00002 | System Type | OLTP, OLAP, OLTP & OLAP | Loại hệ thống |

*Primary Key:* REF_DATA_TYP_ID.

Trong ví dụ trên, trường **REF_DATA_NM** tại 2 bản ghi đều đang có nhiều giá trị trong 1 ô.

###### 1.1.2.1.2. Chuẩn 1NF

Để đạt chuẩn 1NF là tách các giá trị thành từng bản ghi riêng:

`reference_data_type`

| NO | REF_DATA_TYP_ID | REF_DATA_TYP_NM | REF_DATA_NM | DESCRIP |
| ---: | :--- | :--- | :--- | :--- |
||🗝️||||
| 1 | REF00001 | Business Type | ERP | Loại nghiệp vụ |
| 2 | REF00001 | Business Type | DATA | Loại nghiệp vụ |
| 3 | REF00001 | Business Type | BANKING | Loại nghiệp vụ |
| 4 | REF00002 | System Type | OLTP | Loại hệ thống |
| 5 | REF00002 | System Type | OLAP | Loại hệ thống |
| 6 | REF00002 | System Type | OLTP & OLAP | Loại hệ thống |

##### 1.1.2.2. 2NF
> Second normal form (2NF): Ensures each entity has the minimal primary key and that every attribute depends on the complete primary key.

> Đảm bảo mỗi thực thể có khóa chính tối thiểu, và mọi thuộc tính đều phụ thuộc vào toàn bộ khóa chính.

- Second Normal Form là chuẩn 2NF.
- Đã đạt chuẩn 1NF.
- Mọi thuộc tính không phải khóa phải phụ thuộc hoàn toàn vào toàn bộ khóa chính.
- Tự kết luận: Chuẩn này liên quan đến những bảng có *Composite Key*.

###### 1.1.2.2.1. Ví dụ

`companies_portfolio`

| NO | CO_TIN | ID_CRD | PRJ_ID | STR_DT | END_DT | CO | FUL_NM |
| ---: | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
||🗝️|🗝️|🗝️|||||||||||
| 1 | 0102730407 | 001199456789 | PRJ00012 | 01-JAN-25 | 28-FEB-26 | NGV | Đoàn Nhung |
| 2 | 0100686209-166 | 001199456789 | PRJ00007 | 01-AUG-23 | 30-NOV-23 | MOBIFONE IT | Đoàn Nhung |

*Composite Key:* CO_TIN, ID_CRD và PRJ_ID.

Trong ví dụ trên, bảng đã đạt chuẩn 1NF nhưng chưa đạt chuẩn 2NF. Vì trường **CO** không phụ thuộc toàn bộ vào *Composite Key* mà chỉ phụ thuộc vào **CO_TIN**. Tương tự, trường **FUL_NM** chỉ phụ thuộc vào **ID_CRD**.

###### 1.1.2.2.2. Chuẩn 2NF

Để đạt chuẩn 2NF là tách các trường phụ thuộc riêng thành từng bảng riêng:

`companies_portfolio`

| NO | CO_TIN | ID_CRD | PRJ_ID | STR_DT | END_DT |
| ---: | :--- | :--- | :--- | :--- | :--- |
||🗝️|🗝️|🗝️|||
| 1 | 0102730407 | 001199456789 | PRJ00012 | 01-JAN-25 | 28-FEB-26 |
| 2 | 0100686209-166 | 001199456789 | PRJ00007 | 01-AUG-23 | 30-NOV-23 |

`portfolio`
| NO | ID_CRD | FUL_NM |
| ---: | :--- | :--- |
||🗝️||
| 1 | 001199456789 | Đoàn Nhung |

`companies`
| NO | CO_TIN | CO |
| ---: | :--- | :--- |
||🗝️||
| 1 | 0102730407 | NGV |
| 2 | 0100686209-166 | MOBIFONE IT |

##### 1.1.2.3. 3NF
> Third normal form (3NF): Ensures each entity has no hidden primary keys and that each attribute depends on no attributes outside the key (“the key, the whole key and nothing but the key”).

> Đảm bảo mỗi thực thể không có khóa chính ẩn, và mỗi thuộc tính chỉ phụ thuộc vào khóa, không phụ thuộc vào bất kỳ thuộc tính không khóa nào khác (nguyên tắc thường được diễn đạt là: “phụ thuộc vào khóa, toàn bộ khóa, và không gì ngoài khóa”).

- Third Normal Form là chuẩn 3NF.
- Đã đạt chuẩn 2NF.
- Không có thuộc tính không phải khóa nào phụ thuộc bắc cầu vào khóa chính.
- Tự kết luận: Chuẩn này liên quan đến những bảng có *Primary Key*.

###### 1.1.2.3.1. Ví dụ

`reference_data_detail`

| NO | REF_DATA_ID | REF_DATA_TYP_ID | REF_DATA_TYP_NM | REF_DATA_NM |
| ---: | :--- | :--- | :--- | :--- |
||🗝️||||
| 1 | REF00001.001 | REF00001 | Business Type | ERP |
| 2 | REF00001.002 | REF00001 | Business Type | ERP |
| 3 | REF00002.001 | REF00002 | System Type | OLTP |
| 4 | REF00002.002 | REF00002 | System Type | OLAP |

*Primary Key:* REF_DATA_ID.

Trong ví dụ trên, bảng đã đạt chuẩn 1NF và 2NF, nhưng chưa đạt chuẩn 3NF do **REF_DATA_TYP_NM** phụ thuộc bắc cầu vào **REF_DATA_ID** thông qua **REF_DATA_TYP_ID**. Nếu trong câu SELECT thì chỉ cần JOIN qua trường **REF_DATA_TYP_ID** là có thể lấy được **REF_DATA_TYP_NM**. Nên **REF_DATA_TYP_NM** đang bị thừa.

###### 1.1.2.3.2. Chuẩn 3NF

Để đạt chuẩn 3NF là tách bảng trường phụ bắc cầu:

`reference_data_type`

| NO | REF_DATA_TYP_ID | REF_DATA_TYP_NM | DESCRIP |
| ---: | :--- | :--- | :--- |
||🗝️|||
| 1 | REF00001 | Business Type | Loại nghiệp vụ |
| 2 | REF00002 | System Type | Loại hệ thống |

`reference_data_detail`

| NO | REF_DATA_ID | REF_DATA_TYP_ID | REF_DATA_NM |
| ---: | :--- | :--- | :--- |
||🗝️|||
| 1 | REF00001.001 | REF00001 | ERP |
| 2 | REF00001.002 | REF00001 | ERP |
| 3 | REF00002.001 | REF00002 | OLTP |
| 4 | REF00002.002 | REF00002 | OLAP |

##### 1.1.2.4. BCNF
> Boyce / Codd normal form (BCNF): Resolves overlapping composite candidate keys. A candidate key is either a primary or an alternate key. ‘Composite’ means more than one (i.e., two or more attributes in an entity’s primary or alternate keys), and ‘overlapping’ means there are hidden business rules between the keys.

> Giải quyết các Composite Candidate Key bị chồng chéo. Candidate Key có thể là khóa chính hoặc khóa thay thế. ‘Composite’ nghĩa là có nhiều hơn một thuộc tính (tức là hai hoặc nhiều thuộc tính trong khóa chính hoặc khóa thay thế của một thực thể), và ‘overlapping’ nghĩa là tồn tại các quy tắc nghiệp vụ ẩn giữa các khóa.

##### 1.1.2.5. 4NF
> Fourth normal form (4NF): Resolves all many-to-many-to-many relationships (and beyond) in pairs until they cannot be broken down into any smaller pieces.

> Giải quyết tất cả các mối quan hệ nhiều–nhiều–nhiều (và các quan hệ bậc cao hơn) bằng cách tách chúng thành từng cặp cho đến khi không thể phân rã thành các phần nhỏ hơn nữa.

##### 1.1.2.6. 5NF
> Fifth normal form (5NF): Resolves inter-entity dependencies into basic pairs, and all join dependencies use parts of primary keys.

> Giải quyết các phụ thuộc giữa các thực thể bằng cách phân rã thành các cặp cơ bản, và mọi phụ thuộc nối đều chỉ sử dụng các thành phần của khóa chính.

### 1.2. Reference & Master Data

#### 1.2.1. Reference Data
> Reference Data is any data used to characterize or classify other data, or to relate data to information external to an organization (Chisholm, 2001). The most basic Reference Data consists of codes and descriptions, but some Reference Data can be more complex and incorporate mappings and hierarchies. Reference Data exists in virtually every data store. Classifications and categories may include statuses or types (e.g., Order Status: New, In Progress, Closed, Cancelled). External information may include geographic or standards information (e.g., Country Code: DE, US, TR).

> Dữ liệu tham chiếu (Reference Data) là bất kỳ dữ liệu nào được sử dụng để đặc trưng, phân loại các dữ liệu khác, hoặc liên kết dữ liệu với thông tin bên ngoài tổ chức (Chisholm, 2001). Dạng cơ bản nhất của Reference Data bao gồm các mã (codes) và mô tả (descriptions), tuy nhiên một số Reference Data có thể phức tạp hơn, bao gồm các ánh xạ (mappings) và cấu trúc phân cấp (hierarchies). Reference Data tồn tại trong hầu như mọi kho dữ liệu. Các phân loại và danh mục có thể bao gồm trạng thái hoặc loại (ví dụ: Trạng thái đơn hàng: Mới, Đang xử lý, Đã đóng, Đã hủy). Thông tin bên ngoài có thể bao gồm thông tin địa lý hoặc thông tin theo tiêu chuẩn (ví dụ: Mã quốc gia: DE, US, TR).

- Reference Data là Dữ liệu tham chiếu.
- Dữ liệu dùng ở nhiều bảng (danh mục dùng chung).
- Ít thay đổi.
- Dễ mở rộng.

#### 1.2.2. Master Data
> Master Data is data about the business entities (e.g., employees, customers, products, financial structures, assets, and locations) that provide context for business transactions and analysis. An entity is a real world object (person, organization, place, or thing). Entities are represented by entity instances, in the form of data/records.

> Dữ liệu chủ/gốc (Master Data) là dữ liệu về các thực thể nghiệp vụ (ví dụ: nhân viên, khách hàng, sản phẩm, cấu trúc tài chính, tài sản và địa điểm) nhằm cung cấp ngữ cảnh cho các giao dịch nghiệp vụ và hoạt động phân tích. Một thực thể (entity) là một đối tượng trong thế giới thực (con người, tổ chức, địa điểm hoặc sự vật). Các thực thể được biểu diễn thông qua các thể hiện thực thể (entity instances) dưới dạng dữ liệu/bản ghi (records).

- Master Data là Dữ liệu chủ/gốc.
- Đối tượng nghiệp vụ chính.
- Thay đổi thường xuyên.
- Có vòng đời create → update → deactivate.
- Có nhiều thuộc tính.

### 1.3. Metadata
> The most common definition of Metadata, “data about data,” is misleadingly simple. The kind of information that can be classified as Metadata is wide-ranging. Metadata includes information about technical and business processes, data rules and constraints, and logical and physical data structures. It describes the data itself (e.g., databases, data elements, data models), the concepts the data represents (e.g., business processes, application systems, software code, technology infrastructure), and the connections (relationships) between the data and concepts. Metadata helps an organization understand its data, its systems, and its workflows. It enables data quality assessment and is integral to the management of databases and other applications. It contributes to the ability to process, maintain, integrate, secure, audit, and govern other data.

> Định nghĩa phổ biến nhất về Metadata – “dữ liệu về dữ liệu” – tuy đơn giản nhưng lại gây hiểu nhầm. Các loại thông tin có thể được phân loại là Metadata rất đa dạng. Metadata bao gồm thông tin về các quy trình kỹ thuật và nghiệp vụ, các quy tắc và ràng buộc dữ liệu, cũng như các cấu trúc dữ liệu logic và vật lý. Metadata mô tả chính dữ liệu đó (ví dụ: cơ sở dữ liệu, phần tử dữ liệu, mô hình dữ liệu), các khái niệm mà dữ liệu đại diện (ví dụ: quy trình nghiệp vụ, hệ thống ứng dụng, mã phần mềm, hạ tầng công nghệ), và các mối liên kết (quan hệ) giữa dữ liệu và các khái niệm. Metadata giúp tổ chức hiểu được dữ liệu, hệ thống và quy trình làm việc của mình. Nó cho phép đánh giá chất lượng dữ liệu và là một phần không thể thiếu trong việc quản lý cơ sở dữ liệu và các ứng dụng khác. Metadata góp phần nâng cao khả năng xử lý, bảo trì, tích hợp, bảo mật, kiểm toán và quản trị các dữ liệu khác.

> To understand Metadata’s vital role in data management, imagine a large library, with hundreds of thousands of books and magazines, but no card catalog. Without a card catalog, readers might not even know how to start looking for a specific book or even a specific topic. The card catalog not only provides the necessary information (which books and materials the library owns and where they are shelved) it also enables patrons to find materials using different starting points (subject area, author, or title). Without the catalog, finding a specific book would be difficult if not impossible. An organization without Metadata is like a library without a card catalog.

> Để hiểu vai trò thiết yếu của Metadata trong quản lý dữ liệu, hãy tưởng tượng một thư viện lớn với hàng trăm nghìn cuốn sách và tạp chí nhưng lại không có mục lục thẻ. Nếu không có mục lục thẻ, người đọc thậm chí có thể không biết bắt đầu tìm một cuốn sách cụ thể hay một chủ đề cụ thể từ đâu. Mục lục thẻ không chỉ cung cấp thông tin cần thiết (thư viện có những cuốn sách và tài liệu nào, và chúng được đặt ở đâu) mà còn cho phép người sử dụng tìm tài liệu theo nhiều điểm xuất phát khác nhau (theo chủ đề, tác giả hoặc nhan đề). Không có mục lục, việc tìm một cuốn sách cụ thể sẽ rất khó, nếu không muốn nói là không thể. Một tổ chức không có Metadata cũng giống như một thư viện không có mục lục thẻ.

- Metadata là Dữ liệu mô tả dữ liệu.
- Dữ liệu về dữ liệu – mô tả cấu trúc, ý nghĩa và thuộc tính của dữ liệu khác.

#### 1.3.1. Business Glossary

> The purpose of a Business Glossary is to document and store an organization’s business concepts and terminology, definitions, and the relationships between those terms.

> Mục đích của từ điển nghiệp vụ (Business Glossary) là ghi nhận và lưu trữ các khái niệm và thuật ngữ nghiệp vụ, các định nghĩa, cũng như các mối quan hệ giữa các thuật ngữ trong tổ chức.

Từ điển nghiệp vụ (business glossary) cần ghi nhận các thuộc tính từ các thuật ngữ nghiệp vụ, bao gồm:
- Tên thuật ngữ, định nghĩa, từ viết tắt, các từ đồng nghĩa;
- Đơn vị/ứng dụng nghiệp vụ chịu trách nhiệm quản lý thuật ngữ đó;
- Người xác định thuật ngữ và ngày cập nhật;
- Phân loại thuật ngữ theo từng chức năng nghiệp vụ;
- Các định nghĩa cần được giải quyết, bản chất vấn đề và lộ trình hành động của thuật ngữ;
- Những cách hiểu sai về thuật ngữ;
- Các thuật toán hỗ trợ cho định nghĩa;
- Dòng dữ liệu (lineage);
- Nguồn chính thức hoặc nguồn có thẩm quyền của dữ liệu hỗ trợ cho thuật ngữ.

Chú ý: Không nhất thiết là phải có đủ các thông tin trên.

#### 1.3.2. Data Dictionary

> A data dictionary defines the structure and contents of data sets, often for a single database, application, or warehouse. The dictionary can be used to manage the names, descriptions, structure, characteristics, storage requirements, default values, relationships, uniqueness, and other attributes of every data element in a model. It should also contain table or file definitions. Data dictionaries are embedded in database tools for the creation, operation, manipulation of data contained in them. To make this Metadata available to data consumers, it must be extracted from the database or modeling tools. Data dictionaries can also describe in business terminology what data elements are available to the community, provisioned under what security restrictions, and applied in which business process.

> Từ điển dữ liệu (data dictionary) định nghĩa cấu trúc và nội dung của các tập dữ liệu, thường áp dụng cho một cơ sở dữ liệu, ứng dụng hoặc kho dữ liệu cụ thể. Từ điển dữ liệu có thể được sử dụng để quản lý tên gọi, mô tả, cấu trúc, đặc tính, yêu cầu lưu trữ, giá trị mặc định, các mối quan hệ, tính duy nhất, cũng như các thuộc tính khác của mỗi phần tử dữ liệu trong một mô hình. Từ điển dữ liệu cũng nên bao gồm định nghĩa bảng hoặc tệp. Các từ điển dữ liệu thường được tích hợp sẵn trong các công cụ cơ sở dữ liệu nhằm phục vụ cho việc tạo lập, vận hành và thao tác trên dữ liệu được lưu trữ. Để Metadata này có thể được cung cấp cho người sử dụng dữ liệu, nó cần được trích xuất từ cơ sở dữ liệu hoặc các công cụ mô hình hóa. Từ điển dữ liệu cũng có thể mô tả bằng thuật ngữ nghiệp vụ những phần tử dữ liệu nào được cung cấp cho cộng đồng người dùng, được cấp quyền truy cập theo những ràng buộc bảo mật nào, và được áp dụng trong quy trình nghiệp vụ nào.

- Định nghĩa bảng cũng là một phần của Data Dictionary.

#### 1.3.3. Data Quality

> The term Data Quality refers both to the characteristics associated with high quality data and to the processes used to measure or improve the quality of data. These dual usages can be confusing, so it helps to separate them and clarify what constitutes high quality data. Data is of high quality to the degree that it meets the expectations and needs of data consumers. That is, if the data is fit for the purposes to which they want to apply it. It is of low quality if it is not fit for those purposes. Data quality is thus dependent on context and on the needs of the data consumer.

> Thuật ngữ Chất lượng dữ liệu (Data Quality) vừa đề cập đến các đặc tính của dữ liệu có chất lượng cao, vừa đề cập đến các quy trình được sử dụng để đo lường hoặc cải thiện chất lượng dữ liệu. Việc sử dụng song song hai ý nghĩa này có thể gây nhầm lẫn, vì vậy cần tách bạch chúng và làm rõ điều gì cấu thành dữ liệu có chất lượng cao. Dữ liệu được coi là có chất lượng cao khi nó đáp ứng được kỳ vọng và nhu cầu của người sử dụng dữ liệu; tức là phù hợp với mục đích sử dụng mà họ áp dụng. Ngược lại, dữ liệu được coi là có chất lượng thấp nếu nó không phù hợp với các mục đích đó. Do đó, chất lượng dữ liệu phụ thuộc vào ngữ cảnh và nhu cầu của người tiêu dùng dữ liệu.

- Việc kiểm soát dữ liệu đầu vào tại các Bảng dữ liệu cũng được coi là Data Quality. 
- Giải pháp là viết SQL kiểm tra/tạo Procedure kiểm tra từng bảng dữ liệu.

## 3. Types of Attributes
### 3.1. Simple Attribute
- Simple Attribute là Thuộc tính đơn.
- Thuộc tính không thể tiếp tục chia nhỏ thành các thành phần con được.

**Ví dụ:** Tại thực thể `portfolio` có thuộc tính **ID_CRD**, **PHN_NUM**, **EMAIL** và **AGE** là những thuộc tính không thể tách nhỏ được. Thật ra **ID_CRD** có thể tách nhỏ được nhưng là khóa thì không nên tách nhỏ, **DESCRIP** có thể tách nhỏ được vì tại đây có thể viết gì cũng được.

![Image](https://github.com/user-attachments/assets/854cd474-44d1-4a49-b7a3-542e90753d34)

### 3.2. Composite Attribute
- Composite Attribute là Thuộc tính phức.
- Thuộc tính có thể được chia tách thành các thành phần.

**Ví dụ:** Tại thực thể `portfolio` có thuộc tính **FUL_NM**, **DOB**, **CONTACT_INFO**, **PERMANENTADDR**, **TEMPORORYADDR**, **CURRENTADDR** và **DESCRIP** là những thuộc tính có thể tách nhỏ được.

![Image](https://github.com/user-attachments/assets/d831bc7d-75b5-422c-8661-c0ace009f574)

### 3.3. Single-Valued Attribute
- Single-Valued Attribute là Thuộc tính đơn trị (1 giá trị).
- Thuộc tính chỉ nhận một giá trị duy nhất cho mỗi thực thể.

**Ví dụ:** Tại thực thể `portfolio` có thuộc tính **ID_CRD**, **FUL_NM**, **DOB**, **AGE** và **DESCRIP** là những thuộc tính chỉ nhận một giá trị duy nhất cho mỗi thực thể.

![Image](https://github.com/user-attachments/assets/1e212751-5353-4600-adb7-4155a8158ba7)

### 3.4. Multi-Valued Attribute
- Multi-Valued Attribute là Thuộc tính đa trị (nhiều giá trị).
- Thuộc tính có thể nhận nhiều giá trị cho mỗi thực thể.

**Ví dụ:** Tại thực thể `portfolio` có thuộc tính **PHN_NUM**, **EMAIL** và **ADDR** là những thuộc tính có thể nhận nhiều giá trị cho mỗi thực thể.

![Image](https://github.com/user-attachments/assets/a5014b12-a6d2-4e2b-8f30-5363ffb15c64)

### 3.5. Derived Attribute
- Derived Attribute là Thuộc tính dẫn xuất.
- Thuộc tính được suy ra từ thuộc tính khác.

**Ví dụ:** Tại thực thể `portfolio` có thuộc tính **AGE** được suy ra từ thuộc tính **DOB**.

![Image](https://github.com/user-attachments/assets/9bae8249-f2c8-4d25-8f3c-2a8e79e1a989)

### 3.6. Complex Attribute
- Complex Attribute là Thuộc tính phức tạp.
- Thuộc tính bao gồm Composite Attribute và Multi-Valued Attribute ghép lại. Hiếm khi sử dụng.

**Ví dụ:** Tại thực thể `portfolio` có thuộc tính **CONTACT_INFO** được ghép từ thuộc tính **ADDRESS** - Thuộc tính phức và thuộc tính **EMAIL** - Thuộc tính đa trị.

![Image](https://github.com/user-attachments/assets/9680758e-9e37-439d-9e73-2a0ee7fcb43d)

### 3.7. Stored Attribute
- Stored Attribute là Thuộc tính lưu trữ.
- Thuộc tính được lưu trữ trong cơ sở dữ liệu.

**Ví dụ:** Tại thực thể `portfolio` thì thuộc tính **ID_CRD**, *FUL_NM*, **DOB**, **PHN_NUM**, **EMAIL** và **ADDRESS** được lưu trữ trong cơ sở dữ liệu.

![Image](https://github.com/user-attachments/assets/8526a8eb-c345-47e3-8ee0-d933c3e29048)

### 3.8. Key Attribute
- Key Attribute là Thuộc tính khóa.
- Thuộc tính xác định duy nhất một thực thể trong tập thực thể.

**Ví dụ:** Tại thực thể `portfolio` có thuộc tính **ID_CRD** xác định duy nhất một Nhân viên trong tập Nhân viên.

![Image](https://github.com/user-attachments/assets/566f49bf-7eec-4e83-b310-9b818ecd630e)

### 3.9. Null Attribute
- Null Attribute là Thuộc tính rỗng.
- Thuộc tính có thể có giá trị hoặc để trống (nhận giá trị NULL).

**Ví dụ:** Tại thực thể `portfolio` có thuộc tính **DESCRIP** là mô tả Nhân viên, có thể điền hoặc không điền gì.

![Image](https://github.com/user-attachments/assets/0107afee-20c2-44ff-8b45-c48fd62be110)

### 3.10. Descriptive Attribute
- Descriptive Attribute là Thuộc tính mô tả.
- Thuộc tính cung cấp thêm thông tin cho thực thể (có thể hiểu là ngoại trừ khóa chính thì tất cả đều là Thuộc tính mô tả).

**Ví dụ:** Tại thực thể `portfolio`, trừ Thuộc tính khóa là **ID_CRD** thì các thuộc tính còn lại đều mô tả Nhân viên.

![Image](https://github.com/user-attachments/assets/9971fee0-7082-4c1c-8f70-b063e39439ae)
