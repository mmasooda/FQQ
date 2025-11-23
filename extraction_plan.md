# FQQ Simplex Fire Alarm Quotation File - Reverse Engineering Analysis

## FILE OVERVIEW
**Filename:** FQQ_Simplex_1-6-4-2.xlsm
**Type:** Excel Macro-Enabled Workbook
**Total Sheets:** 38 sheets
**Purpose:** Fast Quote/Quotation tool for Simplex Fire Alarm Systems

---

## SHEET-BY-SHEET ANALYSIS

### KEY DATA SHEETS (Primary Information Sources)

#### 1. **Home Sheet** - Navigation/Welcome
- Purpose: Landing page with project initialization
- Key Fields: Project Name (E4)

#### 2. **Data Sheet** - Configuration Database (500 rows × 57 columns)
- Purpose: Central configuration and lookup database
- Contains:
  - Wire gauge specifications (18 AWG, 16 AWG, 14 AWG, 12 AWG)
  - Temperature ratings (75°C, 50°C, 20°C)
  - Battery configurations
  - System settings (UOM, panel types, device applications)
  - Named ranges for dropdowns and lookups

#### 3. **Appl Data Sheet** - Appliance Database (1,015 rows × 22 columns)
- Purpose: Complete catalog of fire alarm appliances
- Structure:
  - Column A: Sequential numbering
  - Column D: Type (Wall Horn, Wall Horn Strobe, etc.)
  - Column F: Appliance name
  - Column G: Part Code (e.g., 49AO-APPLW)
  - Column I: Description
  - Column J: Setting reference
  - Column M: Unit Loads
  - Column N: Icon reference
- Contains all notification appliances and their specifications

#### 4. **MXData Sheet** - MX Loop Devices (353 rows × 33 columns)
- Purpose: ESMX protocol device database
- Contains:
  - Device IDs, descriptions, settings
  - DC/AC unit specifications
  - Isolator and LED information
  - SKU mappings (up to 4 SKUs per device)
  - Standby/Alarm current calculations

#### 5. **MXData2 Sheet** - MX Device Details (86 rows × 13 columns)
- Purpose: Detailed electrical specifications for MX devices
- Contains SKU-level data for modules and devices

---

## CIRCUIT DESIGN SHEETS (Empty but Structured)

### 6-11. **Circuit Configuration Sheets**
- IDNet (3,358 rows) - IDNet protocol circuits
- IDNAC (196 rows) - Addressable NAC circuits  
- NAC (1,233 rows) - Conventional NAC circuits
- Third Party (183 rows) - Third-party device integration
- ESMX Loop (231 rows) - ESMX protocol loops
- Quick Picks (3,729 rows) - Pre-configured device selections

*Note: These are currently empty but have massive capacity for circuit design*

---

## PANEL CONFIGURATION SHEETS

### 12-17. **Panel Types** (Empty but Ready)
- 2004FS (220 rows)
- 2008FS (402 rows)  
- 2050FS (446 rows)
- 2250FS (460 rows)
- 4007ES Panel (174 rows)
- ExtenderPlus (87 rows)

### 18-20. **Active Panel Sheets**
#### **4017ES Sheet** (259 rows × 60 columns)
- Contains configuration options for 4017ES panels
- Block configurations (Panel1-4, NACtype, Panel, Block_B)
- Color coding (RGB values)
- Battery calculations (Standby/Alarm)
- SKU mappings (Parent/Child)

#### **Remote AMP Sheet** (96 rows × 60 columns)
- Remote amplifier configurations
- NAC expander options
- Color variants (Red/Platinum)

#### **Remote IDNAC AMP Sheet** (96 rows × 60 columns)  
- Remote IDNAC amplifier configurations
- Similar structure to Remote AMP

---

## UTILITY & CALCULATION SHEETS

### 21. **File Import Sheet** (902 rows × 75 columns)
- Import/export functionality for circuit data
- Spare capacity calculations
- IDNet information processing

### 22. **Labor Sheet** (937 rows × 45 columns)
- Labor cost calculations (currently empty)

### 23. **BOM Sheet** (1,000 rows × 7 columns)
- Bill of Materials output (currently empty)

### 24-25. **Battery Sheets**
#### **Battery Selection** (2,030 rows × 55 columns)
- Battery set configurations (Set 0 through Set 8)
- Product descriptions and part codes
- Standby/Alarm amp calculations
- Device code mappings

#### **Battery Report** (1,465 rows × 36 columns)
- Detailed battery calculation reports
- Project information fields
- Standby hours and alarm minutes settings

### 26. **Battery Report Output** (1,465 rows × 36 columns)
- Final formatted battery reports

---

## DESIGN & ANALYSIS TOOLS

### 27. **IDNAC P2P Sheet** (22 rows × 127 columns)
- Point-to-point IDNAC circuit design
- Contains example devices:
  - Wall Horn (49AO-APPLW)
  - Wall Horn Strobe (various candela ratings)
- Circuit calculations and validations

### 28-29. **Project Views**
- **Project View** (12 rows × 16 columns): IDNet project summary
- **ESMX Project View** (11 rows × 15 columns): ESMX project summary

### 30. **Rep Batts Sheet** (52 rows × 33 columns)
- Repeater battery calculations
- Circuit-specific battery requirements

### 31-32. **Drawing Sheets** (Empty)
- Circuit Drawing
- Drawing Design

### 33. **Install View Sheet** (12 rows × 19 columns)
- Installation view for all circuits

### 34. **Tool Boxes Sheet** (101 rows × 57 columns)
- Device configuration toolbox
- Custom appliance definitions
- Setting combinations for various device types

### 35. **NAC P2P Sheet** (218 rows × 37 columns)
- Point-to-point NAC circuit design (currently empty)

### 36. **ESMX Loop Designer** (12 rows × 53 columns)
- ESMX loop design tool
- Device counting by type (Photo, Heat, Duct detectors)
- Base configurations (Standard, Continuity, Sounder)
- Module selections

### 37. **Icons Sheet** (Empty)
- Icon definitions for visual display

### 38. **Summary Sheet** (Empty)
- Summary report generation

---

## KEY RELATIONSHIPS IDENTIFIED

### Part Number Structure
1. **Appliance Part Codes** → Stored in "Appl Data" sheet
2. **Panel SKUs** → Stored in panel-specific sheets (4017ES, etc.)
3. **MX Device SKUs** → Stored in MXData/MXData2 sheets

### Data Flow
```
Home → User Input
  ↓
Data Sheet → Configuration Settings
  ↓
Appl Data / MXData → Device Catalog
  ↓
Circuit Sheets (IDNet/NAC/ESMX) → Circuit Design
  ↓
Panel Sheets → Panel Configuration
  ↓
Battery Selection → Power Calculations
  ↓
BOM / Reports → Final Output
```

### Calculation Dependencies
- Wire resistance calculations use temperature and gauge
- Battery calculations use standby hours + alarm minutes
- Circuit capacity based on device loads and wire specifications
- Voltage drop calculations for P2P circuits

---

## EXTRACTION STRATEGY

### Phase 1: Master Data Extraction
1. Extract "Appl Data" → Complete appliance catalog
2. Extract "MXData" + "MXData2" → MX device catalog
3. Extract "Data" sheet → Configuration lookups

### Phase 2: Panel Configurations
4. Extract "4017ES" → Panel options
5. Extract "Remote AMP" → Amplifier options
6. Extract "Remote IDNAC AMP" → IDNAC amplifier options

### Phase 3: Design Templates
7. Extract "Tool Boxes" → Device combinations
8. Extract "IDNAC P2P" → Circuit design examples
9. Extract "ESMX Loop Designer" → Loop design rules

### Phase 4: Calculation Logic
10. Extract "Battery Selection" → Battery sizing logic
11. Extract formulas from all sheets → Business rules

---

## NEXT STEPS

1. Create individual CSV/Excel files for each major data table
2. Document all part numbers with descriptions
3. Map relationships between sheets
4. Extract formulas and business logic
5. Create a data dictionary

EOF
cat extraction_plan.md
