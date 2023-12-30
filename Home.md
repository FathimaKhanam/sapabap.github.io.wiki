# HOW TO CREATE A BUTTON IN REPORT PROGRAM ALV Output SE38 IN SAP ABAP: Step by Step Procedure to add Button in Application Toolbar
### https://www.linkedin.com/pulse/how-create-button-report-program-alv-output-se38-sap-abap-khanam-tfpec
 
![image](https://github.com/FathimaKhanam/github-upload/assets/88021432/3e12e43d-7af5-433c-a1eb-0c85dc8eaf4d)

Step-1: Go to SE90 transaction.
Expand the Objects from the left 'Repository Information System' section as follows.
i.e., Repository Information System >> Program Library >> Program Subobjects >> GUI Status
Double click on GUI Status and enter Program Name as 'SAPLKKBL' and Execute.
 
![image](https://github.com/FathimaKhanam/github-upload/assets/88021432/2bf9a0ba-0635-4417-a546-046f90e46461)

Upon executing, we will see the list of available GUI Status

Step-2: Select the CHECKBOX corresponds to STANDARD.

From Menu, go to GUI Status >> Copy (Click On COPY)
 
![image](https://github.com/FathimaKhanam/github-upload/assets/88021432/a039c872-7fa1-4f2a-89ca-3dc6e51bfb4d)


Step-3: Popup window appears, fill the details as follows and click on 'COPY'.

![image](https://github.com/FathimaKhanam/github-upload/assets/88021432/86afde18-3ec8-4410-aca6-26aa78277dd5)

  
Step-4: Below window will appears, click on 'COPY'. 

![image](https://github.com/FathimaKhanam/github-upload/assets/88021432/d638f2fb-5c47-4b7c-8565-e0b22fb9840a)


Step-5: Now the GUI status is copied to your program. This can be seen as below.
 
![image](https://github.com/FathimaKhanam/github-upload/assets/88021432/4535b576-77f8-4bab-9988-dfc311db997a)


Step-6: Double click on the 'ZSTANDARD' GUI Status. It will take you to below screen.
 
![image](https://github.com/FathimaKhanam/github-upload/assets/88021432/07550515-cbd7-4299-a9b6-c0a15a5faf15)

Step-7: Enter the function code as '&BUT' as shown above and double click on the same to proceed further. 
 
![image](https://github.com/FathimaKhanam/github-upload/assets/88021432/f38a9a13-c59e-42e0-983b-d7ad7bded052)

Upon double clicking following screen appears, select 'Static Text' Radio Button and press OK.

Step-8: Below screen appears, enter Function text, Icon Name and Information Text as show below and press OK.
![image](https://github.com/FathimaKhanam/github-upload/assets/88021432/e77b65d2-78cc-46df-9bf0-1a3ed2e7a842)

As you can see in the above figure, we have selected "WD_BUTTON". You select the icon of your interest by F4 help on Icon name field.

Step-9: Assign Function to function key. In our example we have selected "Shift-F1", then press OK.
![image](https://github.com/FathimaKhanam/github-upload/assets/88021432/11906ea0-05d3-490d-9f50-03a828e12de1)

Step-10: Below screen appears, now validate the data entered and press OK.
![image](https://github.com/FathimaKhanam/github-upload/assets/88021432/9dc6a20d-e15a-45c3-970d-7a057f8b89fb)

Step-11: Upon pressing OK it will take you to below screen.
![image](https://github.com/FathimaKhanam/github-upload/assets/88021432/0d0cb3f3-4b78-4a4b-a3e5-c85cc6c3e0bd)

Save the changes to GUI status and Activate.

Step-12: Now go back to your program. Copy and Paste the below code. SAVE and ACTIVATE the program.

`*&---------------------------------------------------------------------*`

`*& Report  ZTEST_BUTTON `

`*&---------------------------------------------------------------------*`


`REPORT ztest_button.`



`TYPE-POOLS: slis.  " SLIS contains all the ALV data types`



`*&---------------------------------------------------------------------*`

`*& Data Declaration`

`*&---------------------------------------------------------------------*`

`DATA: t_sbook      TYPE TABLE OF sbook,`

`w_layout      TYPE slis_layout_alv.`

`DATA : it_fcat   TYPE slis_t_fieldcat_alv,`
       `wa_fcat   TYPE slis_fieldcat_alv.`



`*&---------------------------------------------------------------------*`

`*& START-OF-SELECTION`

`*&---------------------------------------------------------------------*`

`START-OF-SELECTION.`



`*--Fetch the required data from database table`

  `SELECT * FROM sbook INTO TABLE t_sbook.`



`*--Build field catalog`

  `w_col_pos = w_col_pos + 1.`

  `wa_fcat-fieldname = 'SELKZ'.`

  `wa_fcat-seltext_m = 'Selkz'.`

  `wa_fcat-outputlen = 5.`

  `wa_fcat-col_pos   = w_col_pos.`

  `APPEND wa_fcat TO it_fcat.`

  `CLEAR wa_fcat.`



  `w_col_pos = w_col_pos + 1.`

  `wa_fcat-fieldname  = 'CARRID'.    " Fieldname in the data table`

  `wa_fcat-seltext_m  = 'Airline Name'." Column description`

  `wa_fcat-outputlen = 10.`

  `wa_fcat-col_pos   = w_col_pos.`

  `APPEND wa_fcat TO it_fcat.`

  `CLEAR wa_fcat.`



  `w_col_pos = w_col_pos + 1.`

  `wa_fcat -fieldname  = 'CONNID'.`

  `wa_fcat -seltext_m  = 'Con. No.'.`

  `wa_fcat-outputlen = 10.`

  `wa_fcat-col_pos   = w_col_pos.`

  `APPEND wa_fcat TO it_fcat.`

  `CLEAR wa_fcat.`



  `w_layout-box_fieldname = 'SELKZ'.`

  `w_layout-zebra = 'X'.`

  `w_layout-colwidth_optimize = abap_true.`



`*--Call FM to disaplay data in ALV GRID format`

  `CALL FUNCTION 'REUSE_ALV_GRID_DISPLAY'`
      `EXPORTING`

        `i_callback_program       = sy-repid`

        `i_callback_pf_status_set = 'SUB_PF_STATUS'`

        `i_callback_user_command  = 'USER_COMMAND'`

        `it_fieldcat              = it_fcat`

        `is_layout                = w_layout`

      `TABLES`

        `t_outtab                 = t_sbook.`

      `EXCEPTIONS`

        `program_error            = 1`

        `OTHERS                   = 2.`

    `IF sy-subrc <> 0.`



`*&---------------------------------------------------------------------*`

`*&      Form  SUB_PF_STATUS`

`*&---------------------------------------------------------------------*`

`*  Sub-Routine to Set the PF status`

`*----------------------------------------------------------------------*`

`FORM sub_pf_status USING rt_extab TYPE slis_t_extab..`

  `SET PF-STATUS 'ZSTANDARD'.`

`ENDFORM.                    "zpf_status`



`*&---------------------------------------------------------------------*`

`*&      Form  USER_COMMAND`

`*&---------------------------------------------------------------------*`

`*   Sub-Routine to handle the click on the ALV output`

`*----------------------------------------------------------------------*`

`FORM user_command USING ucomm    LIKE sy-ucomm`
                       `rs_selfield TYPE slis_selfield.`



  `IF ucomm EQ '&BUT'.`

   `MESSAGE 'Custom button is clicked.' TYPE 'S'.`

  `ENDIF.`

`ENDFORM.  "UserCommanD`



Step-13: Execute(F8) the program. Now we can see the newly added BUTTON in application toolbar.

![image](https://github.com/FathimaKhanam/github-upload/assets/88021432/222d61ae-4aac-44fa-b324-8b9d68370ca5) 

Click on the button to see the success message written in the code.

Conclusion:

Thus we have learnt the procedure to add the Button in Application Toolbar in ALV Output.

