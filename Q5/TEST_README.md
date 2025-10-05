# Data Dictionary Tool - Test Files

This folder contains test files to verify the Data Dictionary Tool functionality.

## Test Files

### 1. Simple Test (2 tables)
- **test_simple.json** - Basic users and orders schema (JSON format)
- **test_simple.xml** - Same schema in XML format
- Tests: Basic table relationships, primary keys, foreign keys

### 2. E-Commerce Test (5 tables)
- **test_ecommerce.json** - Complete e-commerce database (JSON format)
- **test_ecommerce.xml** - Same schema in XML format
- Tests: Multiple foreign keys, complex relationships, many-to-many relationships

### 3. School Management Test (6 tables)
- **test_school.json** - School management system (JSON format)
- **test_school.xml** - Same schema in XML format
- Tests: Multiple levels of relationships, comprehensive foreign keys

## How to Test

### Method 1: Copy & Paste
1. Open `Q5.html` in your browser
2. Open any test file (.json or .xml)
3. Copy the entire content
4. Paste into the textarea in Q5.html
5. Select the correct format (JSON/XML)
6. Click "Generate Documentation"

### Method 2: File Upload (if implemented)
1. Open `Q5.html` in your browser
2. Click "Choose File" button
3. Select a test file
4. Click "Generate Documentation"

## Expected Results

✅ **Diagram Tab** should show:
- All tables arranged in a grid
- Blue boxes with table names
- Columns listed inside each table
- 🔑 icon for primary keys
- Blue arrows showing foreign key relationships

✅ **Dictionary Tab** should show:
- Cards for each table
- Column names with data types
- Green "PK" badges for primary keys
- Orange "FK → table.column" badges for foreign keys

✅ **Export Functions** should work:
- Export HTML: Downloads standalone HTML file
- Export PDF: Downloads PDF document

## Test Scenarios

### Simple Test (test_simple.json/xml)
- Expected: 2 tables (users, orders)
- Expected: 1 foreign key arrow (orders → users)
- Expected: 2 primary keys marked with 🔑

### E-Commerce Test (test_ecommerce.json/xml)
- Expected: 5 tables (customers, products, orders, order_items, payments)
- Expected: 4 foreign key relationships
- Expected: order_items has 2 foreign keys (to orders and products)

### School Test (test_school.json/xml)
- Expected: 6 tables (students, instructors, courses, enrollments, assignments, submissions)
- Expected: 6 foreign key relationships
- Expected: Multiple connection arrows creating a complex diagram

## Troubleshooting

**If nothing appears:**
- Check browser console (F12) for errors
- Verify JSON/XML format is valid
- Ensure correct format is selected

**If diagram is cut off:**
- Scroll within the diagram container
- Try exporting to see full diagram

**If arrows don't appear:**
- Verify foreign key references valid table names
- Check that fk format matches expected structure
