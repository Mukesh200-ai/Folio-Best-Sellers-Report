1. Top Sellers (README.md)                                                                                          
                                                                                                                      
    # Folio Society Best Sellers List (COBOL)                                                                         
                                                                                                                      
    A free-format COBOL batch reporting program (`BestSellers.cbl`) that filters and sorts raw book sales             
    transactions, aggregates unit sales per title, joins against a sequential Book Master File, and outputs a         
    formatted Top 10 Best Sellers report.                                                                             
                                                                                                                      
    ## How It Works                                                                                                   
                                                                                                                      
    The program uses COBOL's internal `SORT` verb (`INPUT PROCEDURE` + `OUTPUT PROCEDURE`) to process the input files 
    in a single run:                                                                                                  
                                                                                                                      
    1. **`Select-NormalSales` (`INPUT PROCEDURE`)** — Reads `BOOKSALES.dat` (`LINE SEQUENTIAL`), filters for normal   
    sales (`BSF-SaleStatus = "N"`, ignoring other statuses such as `"F"` and `"R"`), and releases matching records to 
    the sort work file (`TEMP.dat`) keyed on ascending `W-BookNum`.                                                   
    2. **`PrintBestSellersList` (`OUTPUT PROCEDURE`)** — Reads the sorted sales stream, sums `W-Copies` per           
    `W-BookNum`, looks up matching book metadata sequentially in `BOOKMF.dat`, and inserts each book into an in-memory
    Top 10 table (`Book-Rank-TABLE`, `OCCURS 11 TIMES`).                                                              
    3. **Report Output** — Formats and writes the Top 10 ranked books to `BSLIST.rpt` with headings and an            
    end-of-report footer.                                                                                             
                                                                                                                      
    ## Project Files                                                                                                  
                                                                                                                      
    | File | Description |                                                                                            
    | --- | --- |                                                                                                     
    | `BestSellers.cbl` | Free-format COBOL source program |                                                          
    | `BOOKMF.dat` | Sequential Book Master File (13 records, sorted by book number) |                                
    | `BOOKSALES.dat` | Sequential Book Sales File (49 unsorted transaction records) |                                
    | `BSLIST.rpt` | Generated Top 10 Best Sellers report |                                                           
                                                                                                                      
    ## File Layouts                                                                                                   
                                                                                                                      
    ### Book Master File (`BOOKMF.dat`, `LINE SEQUENTIAL`)                                                            
    | Field | Picture | Description |                                                                                 
    | --- | --- | --- |                                                                                               
    | `BMF-BookNum` | `PIC X(5)` | Book number (ascending order) |                                                    
    | `BMF-BookTitle` | `PIC X(25)` | Book title |                                                                    
    | `BMF-AuthorName` | `PIC X(25)` | Author name |                                                                  
                                                                                                                      
    ### Book Sales File (`BOOKSALES.dat`, `LINE SEQUENTIAL`)                                                          
    | Field | Picture | Description |                                                                                 
    | --- | --- | --- |                                                                                               
    | `BSF-BookNum` | `PIC X(5)` | Book number |                                                                      
    | `BSF-Copies` | `PIC 99` | Copies sold in transaction |                                                          
    | `BSF-SaleStatus` | `PIC X` | Sale status (`"N"` = Normal sale) |                                                
                                                                                                                      
    ## Prerequisites                                                                                                  
                                                                                                                      
    - [GnuCOBOL](https://gnucobol.sourceforge.io/) (`cobc`)                                                           
                                                                                                                      
    ## Build & Run                                                                                                    
                                                                                                                      
    Compile from source:                                                                                              
                                                                                                                      
    ```bash                                                                                                           
    cobc -x BestSellers.cbl                                                                                           
                                                                                                                      
  Run the compiled program in the directory containing BOOKMF.dat and BOOKSALES.dat:                                  
                                                                                                                      
    ./BestSellers                                                                                                     
                                                                                                                      
  This generates BSLIST.rpt in the same directory.                                                                    
                                                                                                                      
  Sample Output (BSLIST.rpt)                                                                                          
                                                                                                                      
                        FOLIO SOCIETY BEST SELLERS LIST                                                               
                        ---------------------------------                                                             
                                                                                                                      
                                                                                                                      
     RANK  BOOK NO.         BOOK TITLE                AUTHOR NAME         SALES                                       
                                                                                                                      
      1.    10000   Ringworld                  Larry Niven                1,389                                       
                                                                                                                      
      2.    20000   Dragon Flight              Anne Mc Caffrey              200                                       
                                                                                                                      
      3.    30000   Lensman series             E.E. Doc Smith               100                                       
                                                                                                                      
      4.    40000   The Practice Effect        David Brin                    99                                       
                                                                                                                      
      5.    99999   The Fountains of Paradise  Arthur C. Clark               90                                       
                                                                                                                      
      6.    88888   The Gods Themselves        Isaac Asimov                  80                                       
                                                                                                                      
      7.    77777   Dune                       Frank Herbert                 70                                       
                                                                                                                      
      8.    66666   Doomsday Book              Connie Willis                 60                                       
                                                                                                                      
      9.    55555   The Demolished Man         Alfred Bester                 50                                       
                                                                                                                      
     10.    44444   The Crysalids              John Wyndham                  40                                       
                                                                                                                      
                                                                                                                      
                             *** END OF REPORT ***                                                                    
                                                                                                                      
  Notes & Assumptions                                                                                                 
                                                                                                                      
  • BOOKMF.dat must be sorted in ascending order by BMF-BookNum and contain a matching record for every book number   
  present in BOOKSALES.dat with status "N".                                                                           
  • BestSellers.cbl uses >>SOURCE FORMAT IS FREE.                                                                     
                                                                                                                      
                                                                                                                      
    ---                                                                                                               
                                                                                                                      
    ### 2. Outstanding Invoices Report (`README.md`)                                                                  
                                                                                                                      
    ```markdown                                                                                                       
    # Aromamora Outstanding Invoices Report (COBOL)                                                                   
                                                                                                                      
    A free-format COBOL batch processing and reporting pipeline that converts line-sequential customer and invoice    
    datasets into indexed files and generates a formatted **Outstanding Invoices Report** using the COBOL **Report    
    Writer** module.                                                                                                  
                                                                                                                      
    ## Overview                                                                                                       
                                                                                                                      
    The pipeline consists of three programs:                                                                          
                                                                                                                      
    1. **`CustSeq2Idx.cbl`** — Converts sequential customer test data (`SEQ-CUST.dat`) into an indexed master file    
    (`CUSTMAST.dat`) keyed by customer number, customer name, and country.                                            
    2. **`InvSeq2Idx.cbl`** — Converts sequential invoice test data (`SEQ-INV.dat`) into an indexed file              
    (`INVOICES.dat`) keyed by order number and customer number.                                                       
    3. **`AromaInvoicesRpt.cbl`** — Reads `CUSTMAST.dat` in ascending `Cust-Name` order, looks up matching records in 
    `INVOICES.dat` by customer number, and generates `INVOICES.rpt` using `REPORT SECTION`.                           
                                                                                                                      
    ## Project Files                                                                                                  
                                                                                                                      
    | File | Purpose |                                                                                                
    | --- | --- |                                                                                                     
    | `CustSeq2Idx.cbl` | Converts `SEQ-CUST.dat` (`LINE SEQUENTIAL`) to `CUSTMAST.dat` (`INDEXED`) |                 
    | `InvSeq2Idx.cbl` | Converts `SEQ-INV.dat` (`LINE SEQUENTIAL`) to `INVOICES.dat` (`INDEXED`) |                   
    | `AromaInvoicesRpt.cbl` | Generates `INVOICES.rpt` ordered by `Cust-Name` using Report Writer |                  
    | `SEQ-CUST.dat` | Sample sequential input: 14 customer records |                                                 
    | `SEQ-INV.dat` | Sample sequential input: 36 invoice records |                                                   
    | `CUSTMAST.dat` (+ index files) | Generated indexed customer master file |                                       
    | `INVOICES.dat` (+ index file) | Generated indexed invoice file |                                                
    | `INVOICES.rpt` | Generated 4-page Outstanding Invoices Report |                                                 
                                                                                                                      
    ## Data Layouts & Keys                                                                                            
                                                                                                                      
    ### Customer File (`SEQ-CUST.dat` → `CUSTMAST.dat`)                                                               
    - **Primary Key:** `Cust-Number` (`PIC 9(6)`)                                                                     
    - **Alternate Keys (with duplicates):** `Cust-Name` (`PIC X(25)`), `Cust-Country` (`PIC X(15)`)                   
    - **Other Fields:** `Cust-Address` (`PIC X(40)`), `Cust-Balance` (`PIC S9(5)V99` — `SIGN IS LEADING SEPARATE` in  
    `SEQ-CUST.dat`), `Cust-Date-Last-Ord` (`PIC 9(8)`)                                                                
                                                                                                                      
    ### Invoice File (`SEQ-INV.dat` → `INVOICES.dat`)                                                                 
    - **Primary Key:** `Inv-Order-Number` (`PIC 9(7)`)                                                                
    - **Alternate Key (with duplicates):** `Inv-Cust-Number` (`PIC 9(6)`)                                             
    - **Other Fields:** `Inv-Amount` (`PIC 9(5)V99`)                                                                  
                                                                                                                      
    ## Prerequisites                                                                                                  
                                                                                                                      
    - [GnuCOBOL](https://gnucobol.sourceforge.io/) (`cobc`) with indexed file support                                 
                                                                                                                      
    ## Build & Run                                                                                                    
                                                                                                                      
    Compile the three programs:                                                                                       
                                                                                                                      
    ```bash                                                                                                           
    cobc -x CustSeq2Idx.cbl                                                                                           
    cobc -x InvSeq2Idx.cbl                                                                                            
    cobc -x AromaInvoicesRpt.cbl                                                                                      
                                                                                                                      
  Run the pipeline in order:                                                                                          
                                                                                                                      
    ./CustSeq2Idx                                                                                                     
    ./InvSeq2Idx                                                                                                      
    ./AromaInvoicesRpt                                                                                                
                                                                                                                      
  Expected Console Output                                                                                             
                                                                                                                      
    CustSeq2Idx complete. Records written: 0014                                                                       
    InvSeq2Idx complete. Records written: 0036                                                                        
    Report generated: INVOICES.rpt                                                                                    
                                                                                                                      
  Report Highlights (INVOICES.rpt)                                                                                    
                                                                                                                      
  • Ordered by Customer Name: Uses START CustomerFile KEY IS NOT LESS THAN Cust-Name to traverse customers            
  alphabetically.                                                                                                     
  • Control Breaks & Totals: Groups invoices by Cust-Number (CUSTOMER BALANCE :) and computes the grand total (TOTAL  
  AMOUNT OUTSTANDING : $61,178.28) across all 36 invoices.                                                            
  • Duplicate Name Handling: Customers sharing the same name (e.g., EMERALD BOTANICALS LTD — 100104 and 100114) are   
  reported as separate customer groups because the control break is on Cust-Number.                                   
  • Customers Without Invoices: Customers with no matching records in INVOICES.dat (e.g., 100111 OLIVE GROVE EXTRACTS,
  100112 PACIFIC SCENTS PTY) are omitted from the report.                                                             
  • Pagination: 66-line page limit (HEADING 1, FIRST DETAIL 10, LAST DETAIL 49, FOOTING 58) with GROUP INDICATE re-   
  printing customer names/numbers across page breaks.  
