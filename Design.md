# ER Design (considering micro-service nature)
 
## service -1 (tally-sheets) 

This is the key point of getting data into the system. **Auditing would be very important** 

## service -2 (Summary-sheets)

create summary table based on multiple tally sheets. (have to think about, are we shared tally-sheet db or communicate through the APIs)

## service -3 (Summary report)
2nd level abstraction form that generated based on the summary sheets.  

