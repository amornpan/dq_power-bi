# คู่มือการสร้าง Power BI Dashboard สำหรับ Data Quality Assessment

## ภาพรวม

เอกสารนี้อธิบายขั้นตอนการสร้าง Dashboard สำหรับแสดงผล Data Quality Assessment ใน Power BI

---

## 1. เตรียมข้อมูล

### 1.1 Import ข้อมูลเข้า Power BI

1. เปิด **Power BI Desktop**
2. คลิก **Home** → **Get Data** → **SQL Server** (หรือ CSV/Excel ตามแหล่งข้อมูล)
3. กรอกข้อมูลการเชื่อมต่อ:
   - Server: `34.59.223.196`
   - Database: `TestDB`
   - Table: `loan_data_assessment`
4. คลิก **Load**

### 1.2 ตรวจสอบ Data Types

1. ไปที่ **Model View**
2. ตรวจสอบ columns:
   - `int_rate` → Text
   - `emp_length` → Text
   - `corrected_format_int_rate` → Text (TRUE/FALSE)
   - `corrected_format_emp_length` → Text (TRUE/FALSE)

---

## 2. สร้าง DAX Measures

### 2.1 Label Measures

```dax
DataRowsLabel = "Data Rows:"
ValidityLabel = "Validity:"
CompletenessLabel = "Completeness:"
```

### 2.2 Data Rows

```dax
TotalRows = COUNTROWS(loan_data_assessment)
```

### 2.3 Validity Measures

```dax
ValidRows = 
COALESCE(
    CALCULATE(
        COUNTROWS(loan_data_assessment),
        loan_data_assessment[corrected_format_int_rate] = "TRUE"
    ),
    0
)
```

```dax
InvalidRows = 
COALESCE(
    CALCULATE(
        COUNTROWS(loan_data_assessment),
        loan_data_assessment[corrected_format_int_rate] = "FALSE"
    ),
    0
)
```

### 2.4 Completeness Measures

```dax
NullCount = 
COUNTROWS(
    FILTER(
        loan_data_assessment,
        ISBLANK(loan_data_assessment[int_rate])
    )
) + 0
```

```dax
NotNullCount = 
COUNTROWS(
    FILTER(
        loan_data_assessment,
        NOT(ISBLANK(loan_data_assessment[int_rate]))
    )
) + 0
```

### 2.5 Percentage Measures (Optional)

```dax
ValidityPercent = 
DIVIDE([ValidRows], [TotalRows], 0) * 100
```

```dax
CompletenessPercent = 
DIVIDE([NotNullCount], [TotalRows], 0) * 100
```

---

## 3. สร้าง Dashboard Layout

### 3.1 โครงสร้าง Dashboard

```
┌──────────────────────────────────────────────────────────────────────────────┐
│  Data Rows:              │                    1,432,466                      │
│                          │                    TotalRows                      │
├──────────────────────────┼───────────────────────────────────────────────────┤
│                          │  ┌─────────────────┐    ┌─────────────────┐       │
│                          │  │  int_rate       │    │  emp_length     │       │
│  Validity:               │  │   Donut Chart   │    │   Donut Chart   │       │
│                          │  │  FALSE: 100%    │    │  TRUE: 84.16%   │       │
│                          │  │  NULL: 0%       │    │  FALSE: 8.26%   │       │
│                          │  │                 │    │  NULL: 7.57%    │       │
│                          │  └─────────────────┘    └─────────────────┘       │
├──────────────────────────┼───────────────────────────────────────────────────┤
│                          │                                                   │
│  Completeness:           │         (Completeness Charts/Cards)               │
│                          │                                                   │
└──────────────────────────┴───────────────────────────────────────────────────┘
```

### 3.2 สีที่ใช้

| Section | Color Code | สี |
|---------|------------|-----|
| Data Rows | `#9DC3E6` | ฟ้า |
| Validity | `#FFE699` | เหลือง |
| Completeness | `#C6E0B4` | เขียว |

---

## 4. สร้าง Card Visuals

### 4.1 วิธีสร้าง Card

1. ไปที่ **Visualizations** pane
2. เลือก **Card** visual
3. ลาก Measure ไปใส่ใน **Fields**

### 4.2 จัดรูปแบบ Card

1. เลือก Card
2. ไปที่ **Format visual** (ไอคอนแปรงทาสี)
3. ตั้งค่า:

**Visual → Callout values:**
- Horizontal alignment: **Center**
- Font size: ปรับตามต้องการ
- Display units: **None**

**Visual → Category label:**
- Toggle: **Off**

**General → Effects → Background:**
- Toggle: **On**
- Color: เลือกสีตามตาราง

---

## 5. สร้าง Donut Chart

### 5.1 Donut Chart สำหรับ int_rate (corrected_format_int_rate)

1. เลือก **Donut Chart** จาก Visualizations
2. ตั้งค่า:
   - **Legend**: `corrected_format_int_rate`
   - **Values**: Count of `corrected_format_int_rate`
3. ผลลัพธ์จะแสดง:
   - FALSE: 1.43M (100%)
   - NULL: 0M (0%)

```
┌─────────────────────────────────────┐
│  corrected_format_int_rate          │
│  ● FALSE (ฟ้า)     - 1.43M (100%)   │
│  ● NULL (น้ำเงินเข้ม) - 0M (0%)     │
└─────────────────────────────────────┘
```

### 5.2 Donut Chart สำหรับ emp_length (corrected_format_emp_length)

1. เลือก **Donut Chart** จาก Visualizations
2. ตั้งค่า:
   - **Legend**: `corrected_format_emp_length`
   - **Values**: Count of `corrected_format_emp_length`
3. ผลลัพธ์จะแสดง:
   - TRUE: 1.21M (84.16%)
   - FALSE: 0.12M (8.26%)
   - NULL: 0.11M (7.57%)

```
┌─────────────────────────────────────┐
│  corrected_format_emp_length        │
│  ● TRUE (ฟ้า)      - 1.21M (84.16%) │
│  ● FALSE (น้ำเงินเข้ม) - 0.12M (8.26%)  │
│  ● NULL (ส้ม)      - 0.11M (7.57%)  │
└─────────────────────────────────────┘
```

### 5.3 จัดรูปแบบ Donut Chart

1. เลือก Donut Chart
2. ไปที่ **Format visual**
3. ตั้งค่า:

**Legend:**
- Position: Right
- Font size: 10

**Detail labels:**
- Label style: Category, percent of total
- Display units: Millions (M)

**Slices → Colors:**
- TRUE: `#00B0F0` (ฟ้า)
- FALSE: `#002060` (น้ำเงินเข้ม)
- NULL: `#FF6600` (ส้ม)

### 5.4 Completeness Donut Chart (Optional)

สร้าง Calculated Column สำหรับแสดง NULL/NOT NULL:

```dax
IsNull_int_rate = IF(ISBLANK(loan_data_assessment[int_rate]), "NULL", "NOT NULL")
```

```dax
IsNull_emp_length = IF(ISBLANK(loan_data_assessment[emp_length]), "NULL", "NOT NULL")
```

ใช้ column เหล่านี้ใน Donut Chart:
- **Legend**: `IsNull_int_rate` หรือ `IsNull_emp_length`
- **Values**: Count of rows

---

## 6. จัด Layout และตกแต่ง

### 6.1 จัดตำแหน่ง

1. เลือก Visual ที่ต้องการจัด
2. ใช้ **Format** → **General** → **Properties** → **Position**
3. กำหนด X, Y, Width, Height

### 6.2 Alignment

1. เลือกหลาย Visuals (Ctrl + Click)
2. ไปที่ **Format** → **Align**
3. เลือก: Align left, Align center, Distribute horizontally

### 6.3 เพิ่ม Title

1. ไปที่ **Insert** → **Text box**
2. พิมพ์ชื่อ Dashboard
3. จัดรูปแบบตามต้องการ

---

## 7. เพิ่ม Filters (Optional)

### 7.1 Slicer สำหรับ Column Selection

1. เลือก **Slicer** จาก Visualizations
2. เลือก column ที่ต้องการ filter
3. ตั้งค่า Slicer style (Dropdown, List, etc.)

---

## 8. Publish Dashboard

### 8.1 บันทึกและ Publish

1. บันทึกไฟล์: **File** → **Save**
2. Publish: **Home** → **Publish**
3. เลือก Workspace ใน Power BI Service
4. คลิก **Select**

### 8.2 แชร์ Dashboard

1. เปิด Power BI Service (app.powerbi.com)
2. ไปที่ Report ที่ publish
3. คลิก **Share**
4. กรอก email ผู้รับ

---

## 9. สรุป Measures ทั้งหมด

| Measure | สูตร DAX | ใช้งาน |
|---------|----------|--------|
| TotalRows | `COUNTROWS(loan_data_assessment)` | แสดงจำนวน rows ทั้งหมด |
| ValidRows | `COALESCE(CALCULATE(..., = "TRUE"), 0)` | จำนวน valid rows |
| InvalidRows | `COALESCE(CALCULATE(..., = "FALSE"), 0)` | จำนวน invalid rows |
| NullCount | `COUNTROWS(FILTER(..., ISBLANK(...))) + 0` | จำนวน NULL |
| NotNullCount | `COUNTROWS(FILTER(..., NOT(ISBLANK(...)))) + 0` | จำนวนไม่ NULL |

---

## 10. Tips & Best Practices

1. **ใช้ COALESCE หรือ + 0** เพื่อแสดง 0 แทน Blank
2. **ตั้งชื่อ Measure ให้ชัดเจน** เพื่อง่ายต่อการใช้งาน
3. **ใช้ Card แทน Text Box** เพื่อจัดกลางง่ายกว่า
4. **สร้าง Theme** เพื่อใช้สีเดียวกันทั้ง Dashboard
5. **ทดสอบ Refresh** เพื่อให้แน่ใจว่าข้อมูลอัปเดตถูกต้อง

---

## เอกสารอ้างอิง

- [Power BI Documentation](https://docs.microsoft.com/en-us/power-bi/)
- [DAX Reference](https://docs.microsoft.com/en-us/dax/)
- [Power BI Community](https://community.powerbi.com/)
