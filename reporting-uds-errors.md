# Reporting UDS Errors

To make an application fault available as a UDS Diagnostic Trouble Code (DTC):

1. **Configure the DTC in easyConfig.** Under **Error Management → ASW DFC Errors**, set:
   - **UDS DTC**: the base DTC value (`0x8000`–`0xFFFF`).
   - **UDS FTB**: the Failure Type Byte (`0x00`–`0xFF`).

   Together, these fields form the three-byte DTC.

2. **Report the fault to Diagnostic System Management (DSM).** Use
   `bds_dsm_updateDebError` for the interface with integrated pre-debouncing.
   Alternatively, report through the direct Diagnostic Fault Check (DFC)
   interface after handling debouncing in the application.

3. **Check the DFES priority.** A DFC configured as `DFES_NoEntry` is not
   reported by UDS service `0x19` (ReadDTCInformation).

4. **Read the DTC from the diagnostic tester.** The tester requests UDS
   service `0x19`; sub-function `0x02` reports DTCs by status mask.

For details, see [Diagnostic Trouble Code](diagnostic-trouble-code.qmd),
[Diagnostic Debounce and Report Check](diagnostic-debounce-and-report-check.qmd),
[Diagnostic Fault Check](diagnostic-fault-check.qmd), and
[ReadDTCInformation (0x19)](sid---readdtcinformation-(0x19.qmd).
