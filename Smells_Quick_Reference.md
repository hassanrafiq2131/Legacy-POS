# Code and Data Smells - Quick Reference for Screenshots

## Code Smells

### 1. Magic Numbers
- **PointOfSale.java** - Line 8: `private static float discount = 0.90f;`
- **PointOfSale.java** - Line 10: `public double tax=1.06;`
- **POH.java** - Line 114: `itemPrice * 0.1 * daysOverdue`
- **Payment_Interface.java** - Line 211: `* 0.1 *`

### 2. Dead Code
- **POSSystem.java** - Lines 22-27: Commented Windows path code
- **PointOfSale.java** - Lines 19-25: Commented OS detection
- **PointOfSale.java** - Lines 125-171: Entire commented methods
- **Management.java** - Lines 95-108: Commented debug statements
- **POR.java** - Line 24: Commented debug
- **POSSystem.java** - Lines 108, 115, 123: Commented statements

### 3. Empty Catch Blocks
- **Management.java** - Line 272: `catch(IOException e){}`
- **Management.java** - Line 376: `catch(IOException e){}`
- **Inventory.java** - Line 111: `catch(IOException e){}`

### 4. System.out.println Logging
- **POSSystem.java** - Lines 49, 54, 77, 102, 159
- **Management.java** - Lines 57, 61, 130, 141, 145, 195, 227, 249, 253, 353, 357
- **Inventory.java** - Lines 51, 57
- **PointOfSale.java** - Lines 100, 104, 129, 141, 151, 155
- **POS.java** - Lines 38, 42, 88, 120, 124
- **POR.java** - Lines 45, 49, 93, 94, 107, 111
- **POH.java** - Lines 62, 66, 91, 116, 118, 143, 144, 158, 162
- **EmployeeManagement.java** - Lines 37, 80, 85, 144, 148, 190, 196

### 5. Long Methods
- **Management.java** - `addRental()` method: Lines 200-277 (78 lines)
- **Management.java** - `updateRentalStatus()` method: Lines 280-382 (103 lines)
- **Management.java** - `getLatestReturnDate()` method: Lines 66-150 (85 lines)
- **POSSystem.java** - `continueFromTemp()` method: Lines 93-143 (51 lines)

### 6. Code Duplication
- File reading pattern in: POSSystem.java, Management.java, Inventory.java, EmployeeManagement.java
- File writing pattern in: Management.java, Inventory.java, EmployeeManagement.java

### 7. Hardcoded File Paths
- **POSSystem.java** - Line 10: `"Database/employeeDatabase.txt"`
- **PointOfSale.java** - Line 15: `"Database/couponNumber.txt"`
- **PointOfSale.java** - Line 17: `"Database/temp.txt"`
- **Management.java** - Line 8: `"Database/userDatabase.txt"`
- **EmployeeManagement.java** - Line 7: `"Database/employeeDatabase.txt"`

### 8. Poor Error Messages
- **Management.java** - Line 57: `"cannot open userDB"`
- **Management.java** - Line 61: `"ioexception"`
- **Management.java** - Line 195: `"cannot write to userDB"`

### 9. Tight Coupling
- **Management.java** - Direct file I/O in business logic
- **Inventory.java** - File I/O mixed with inventory logic
- **EmployeeManagement.java** - File operations in employee management

### 10. God Class
- **Management.java** - Entire file (387 lines) - too many responsibilities

### 11. Primitive Obsession
- **Management.java** - Line 88: `Long.parseLong(line.split(" ")[0])`
- **Management.java** - Line 102: `line.split(" ")[i].split(",")[2]`
- **POSSystem.java** - Line 39: `lineSort = line.split(" ")`

### 12. Inconsistent Naming
- Classes: `Login_Interface` (underscore) vs `PointOfSale` (camelCase)

## Data Smells

### 1. Plain Text Passwords
- **Employee.java** - Password stored as plain string
- **EmployeeManagement.java** - Line 28: Password written to file
- **POSSystem.java** - Line 41: Password read from file
- **Database file**: `Database/employeeDatabase.txt` - Check file format

### 2. No Input Validation
- **PointOfSale.java** - `enterItem()`: No validation
- **Management.java** - `checkUser()`: No phone validation
- **PointOfSale.java** - `creditCard()`: Only length check

### 3. Inconsistent Data Formats
- **Management.java** - Line 102: Mixed parsing (space and comma)
- **POSSystem.java** - Line 39: Space-separated
- **Management.java** - Line 88: Different parsing strategy

### 4. No Data Integrity Checks
- **Inventory.java** - No existence check before update
- **EmployeeManagement.java** - No duplicate username check
- **Management.java** - No foreign key validation

### 5. File-Based Storage
- All data persistence - No transactions, no ACID properties
- **Management.java** - `addRental()`: Read-modify-write without locking

### 6. No Data Encryption
- All database files in `Database/` folder - Plain text storage

### 7. Hardcoded Database Paths
- Same as Code Smell #7

### 8. No Backup Strategy
- System-wide - No backup mechanism visible

### 9. Race Conditions
- **Management.java** - `addRental()`: No file locking (Lines 200-277)
- **Inventory.java** - `updateInventory()`: No concurrent control (Lines 67-116)
- **EmployeeManagement.java** - `update()`: No locking (Lines 97-154)

### 10. Data Clumps
- **Management.java** - Rental data as concatenated strings
- **POSSystem.java** - Employee data as space-separated string

## Best Screenshots to Take

### High Priority Screenshots:
1. **Plain Text Password** - `EmployeeManagement.java` Line 28 + `employeeDatabase.txt` file
2. **Empty Catch Block** - `Management.java` Line 272 or 376
3. **Long Method** - `Management.java` `addRental()` method (Lines 200-277)
4. **Magic Numbers** - `PointOfSale.java` Lines 8-10
5. **System.out.println** - Any file showing multiple occurrences
6. **Dead Code** - `PointOfSale.java` Lines 125-171 (commented methods)
7. **Primitive Obsession** - `Management.java` Line 102 (complex string parsing)
8. **File I/O in Business Logic** - `Management.java` `addRental()` method

### Medium Priority:
9. **Hardcoded Paths** - Multiple files showing `"Database/..."` strings
10. **Poor Error Messages** - `Management.java` Line 57 or 61
11. **Code Duplication** - Show similar file reading code in 2+ files
12. **No Validation** - `PointOfSale.java` `creditCard()` method

