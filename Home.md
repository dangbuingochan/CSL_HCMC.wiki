# Data

## Building_data

Function

FAR

Stories

BCR

Height

Total jobs

Word EN (1 survey form for household head and 1 survey form for all member)

excel file VN (Read survey forms to match information)

## Surveyfile

# LFS

Year: 2011 - 2014

Info: demographic characteristic, employment status.

Problem:

Have no region code => scale down in HCMC only. Can divide data to 2 group (1) urban, (2) rural.

# Housetrans

Year: 2014

Number of obs: 20,000 households

Info: demographic characteristic (age, gender, occupation, income,..)

Transportation behavior -> OD matrix 2014

Problem:

Have only obs in 2014 -> how to predict for 2021 and 2030?

14/40 wards in model area don't have obs.

Income: 15 ranges. When combine to 3 groups: (**1**) <10 mils/month, (**2**) 10-30mils/month, (**3**) >30mils/month => too few obs belong to group 2, 4 ward have no obs in this group.

# VHLSS

## Shapefile

# Road_network

# Building

# Land use

## Data need

**Data need for each scenario** 

**As a starting point, from the 4 scenarios we will need the following files listed below. For the current scenario we can use current data, for the 2021 scenario, we can use historical data, and for the  2030 scenario we can use the projected data**

## POIs

# Education

## List

Primary school

Secondary school

High school

Colleague

University

## How to calculate

**Assumption:**

- **Secondary school dominantly**
- standard: **8sqm/student** (13/2020/TT-BGDƒêT)

given:

- number of student (a)
- **number of class (b)** (**assume 30 students / class**)

(or)

- total constructed area: (ca) ‚Üí number of student = (ca)/8 = (a)

employee:

- **Director board: 3 (x) - income 10 - 30 million vnd.**
- **Teacher: 1,9** x b (y) **- income 10 - 30 million vnd.**
- **Staff: 10 (z)  - income <10 million vnd.**

**total employee = x + y + z**

## Reference

[https://thuvienphapluat.vn/van-ban/Lao-dong-Tien-luong/Thong-tu-16-2017-TT-BGDDT-khung-vi-tri-viec-lam-so-luong-nguoi-lam-co-so-giao-duc-pho-thong-355050.aspx](https://thuvienphapluat.vn/van-ban/Lao-dong-Tien-luong/Thong-tu-16-2017-TT-BGDDT-khung-vi-tri-viec-lam-so-luong-nguoi-lam-co-so-giao-duc-pho-thong-355050.aspx)

[https://thuvienphapluat.vn/van-ban/Tai-chinh-nha-nuoc/Thong-tu-13-2020-TT-BGDDT-tieu-chuan-co-so-vat-chat-truong-mam-non-tieu-hoc-trung-hoc-co-so-443719.aspx](https://thuvienphapluat.vn/van-ban/Tai-chinh-nha-nuoc/Thong-tu-13-2020-TT-BGDDT-tieu-chuan-co-so-vat-chat-truong-mam-non-tieu-hoc-trung-hoc-co-so-443719.aspx)

# Medical

## List

Hospital

Medical center

Clinic

Commune unit

## How to calculate

**Assumption:**

- **each ward has 1 commune unit, population range <100.000 ; standard: 7sqm/unit**
- **private clinic/ hospital: same**
- **standard for beds: 70sqm/bed** ; 1,2 employee/beds (Depend on range of medical facilities)

given:

- 15 wards: **10 person/commune unit.**
- other type: based on floor area
- **private clinic (ph√≤ng kh√°m bs abc xyz): 5 people each.**

Employee:

**commune unit: 5x15 =**

other:

- total beds = total floor areas / 70 = (a)

**total employee = 1,5 x (a)**

## Reference

**[https://thuvienphapluat.vn/van-ban/Bo-may-hanh-chinh/Thong-tu-lien-tich-08-2007-TTLT-BYT-BNV-huong-dan-dinh-muc-bien-che-su-nghiep-trong-cac-co-so-y-te-nha-nuoc-21511.aspx](https://thuvienphapluat.vn/van-ban/Bo-may-hanh-chinh/Thong-tu-lien-tich-08-2007-TTLT-BYT-BNV-huong-dan-dinh-muc-bien-che-su-nghiep-trong-cac-co-so-y-te-nha-nuoc-21511.aspx)**

**[https://vanbanphapluat.co/tcvn-9213-2012-benh-vien-quan-huyen-tieu-chuan-thiet-ke](https://vanbanphapluat.co/tcvn-9213-2012-benh-vien-quan-huyen-tieu-chuan-thiet-ke)**

# Commercial Service

## List

Market

Groceries

Shop

Restaurant

Hotel

## How to calculate

**3% Floor for management.  (TCVN 9211-2012 - Market design)**

**Standard for each unit ¬¨ 20 sqm per capita  (TCVN 9211-2012 - Market design) . assuming each unit have 5 employees.**

No. of employees: supermarket case

1. [total area of office (3% S) / office used standard (6 sqm/person)] ----- **3% x total floor area /6 = a**
2. [total area of sale (40% S - constructed) / standard ] --------- **[40% x total floor area / 20 ] x 5 = b**

**total employee = a + b**

**shop (house): 5 employee/shop**

## Reference

**[https://nganhangphapluat.thukyluat.vn/tu-van-phap-luat/xay-dung--do-thi/ve-viec-ap-dung-tcvn-61611996-cho-va-trung-tam-thuong-mai--tieu-chuan-11860](https://nganhangphapluat.thukyluat.vn/tu-van-phap-luat/xay-dung--do-thi/ve-viec-ap-dung-tcvn-61611996-cho-va-trung-tam-thuong-mai--tieu-chuan-11860)**

**[https://luatvietnam.vn/xay-dung/tieu-chuan-tcvn-4319-2012-nguyen-tac-thiet-ke-nha-va-cong-trinh-cong-cong-160299-d3.html](https://luatvietnam.vn/xay-dung/tieu-chuan-tcvn-4319-2012-nguyen-tac-thiet-ke-nha-va-cong-trinh-cong-cong-160299-d3.html)**

**[https://vanbanphapluat.co/tcvn-6161-1996-phong-chay-chua-chay-cho-va-trung-tam-thuong-mai-yeu-cau-thiet-ke](https://vanbanphapluat.co/tcvn-6161-1996-phong-chay-chua-chay-cho-va-trung-tam-thuong-mai-yeu-cau-thiet-ke)**

**TCVN 9211-2012 - Market design**

## Other enriched data

# Camera in roads

# Telecom

# Questionaries

# Others

## OD matrix


- [x] 2014
- [x] 2018
- [ ] 2021
- [ ] 2030

![Image from Data](https://media.milanote.com/p/resized/1LQRoh1tFnb2fh/1LQRoh1tFnb2fh-D8EBH-large.png)

![Image from Data](https://media.milanote.com/p/resized/1LQRrb1tFnb2fm/1LQRrb1tFnb2fm-lLp8Z-large.png)

