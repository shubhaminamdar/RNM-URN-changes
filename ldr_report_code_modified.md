*----------------------------------------------------------------------*
\* CLASS lcl_road_sr DEFINITION
*----------------------------------------------------------------------* *
*----------------------------------------------------------------------\*

CLASS lcl_road_sr DEFINITION FINAL. \*Changes for CD 8016708 by RIGV_007
PUBLIC SECTION.

    TYPES: BEGIN OF lty_log_error,
           unq_ref_no TYPE zunq_ref_no,
           invoice TYPE zinvoice1,
           status TYPE string,
           END OF lty_log_error,
           ltt_log TYPE TABLE OF lty_log_error.

    CLASS-DATA: gt_tlexcl TYPE  ui_functions,
                gw_flag TYPE char1.

    CLASS-METHODS: road_sr_get_data,
                   road_sr_get_qwik_data,
                   road_sr_get_jio_data,
                   road_sr_get_crm_data,
                   get_crosserver_data,
                   road_sales_inv_fetch_data,
                   road_sales_inv_fetch_qwik_data,
                   road_ril_to_cust_fetch_data,
                   road_ril_to_cust_qwik_data,
                   create_obj,
                   create_fcat,
                   create_invoice_ril_fcpl,
                   display_irn_status,
                   create_invoice_ril_cust,
                   process_fcpl_trans,

-                 create_inv_fcpl_trans,
                     arrange_fields,
                     create_fi_doc,
                     display_alv,
                     exc_tool,
                     filter_shipment,
                     filter_qwik_shipment,
                     attach_pdf,
                     display_log IMPORTING lt_log TYPE ltt_log,
                     user_command FOR EVENT user_command OF cl_gui_alv_grid
                        IMPORTING e_ucomm  sender,

                     toolbar FOR EVENT toolbar OF cl_gui_alv_grid
                         IMPORTING e_object e_interactive,

                     hotspot_click FOR EVENT hotspot_click OF cl_gui_alv_grid
                         IMPORTING e_row_id
                                   e_column_id
                                   es_row_no,

                     reverse_ld_inv
                       IMPORTING
                         p_ucomm TYPE sy-ucomm,
                         get_mfgrp.

ENDCLASS. "lcl_road_shrt_rcv DEFINITION
*----------------------------------------------------------------------*
\* CLASS lcl_road_sr IMPLEMENTATION
*----------------------------------------------------------------------* *
*----------------------------------------------------------------------\*
CLASS lcl_road_sr IMPLEMENTATION. METHOD road_sr_get_data.

    TYPES: BEGIN OF lty_ref,
           tknum TYPE tknum,
           unq_ref_no TYPE zunq_ref_no,
           remarks TYPE z1remark,
           indicator TYPE char1,
           END OF lty_ref,

           BEGIN OF lty_bkpf,
           bukrs TYPE bukrs,
           belnr TYPE belnr_d,
           gjahr TYPE gjahr,
           xblnr TYPE xblnr1,
           END OF lty_bkpf,

           BEGIN OF lty_vbrk,
           vbeln TYPE vbeln_vf,
           inco1 TYPE inco1,
           END OF lty_vbrk,

           BEGIN OF lty_kna1,
           kunnr TYPE kunnr,
           name1 TYPE name1_gp,
           END OF   lty_kna1,

           BEGIN OF lty_lfa1,
           lifnr  TYPE lifnr,
           name1 TYPE name1_gp,
           END OF   lty_lfa1,

           BEGIN OF lty_chrg_code,
           chrg_code TYPE kschl,
           END OF lty_chrg_code.


    DATA:
          lt_xblnr      TYPE TABLE OF xblnr1,
          lt_shortage   TYPE TABLE OF zsce_shortage_gt,
          lt_ref        TYPE TABLE OF lty_ref,
          lt_bkpf       TYPE TABLE OF lty_bkpf,
          lt_vbrk       TYPE TABLE OF lty_vbrk,
          lw_shortage   TYPE          zsce_shortage_gt,

-        lv_net_val    TYPE          netwr_fp,
            lw_vbrk       TYPE          lty_vbrk,
            lw_shortage_t TYPE          zsce_shortage_gt,

-        lv_tabix      TYPE          sy-tabix,
            lw_bkpf       TYPE          lty_bkpf,
            lw_ref        TYPE          lty_ref,
            lw_final      TYPE          lty_final,
            lw_flag       TYPE          char1,
            lt_kna1     TYPE TABLE OF lty_kna1,
            lw_kna1     TYPE TABLE OF lty_kna1,
            lt_lfa1     TYPE TABLE OF lty_lfa1,
            lw_lfa1     TYPE          lty_lfa1,
            lt_chrg_code TYPE RANGE OF kschl,
            lw_chrg_code LIKE LINE  OF lt_chrg_code.

    FIELD-SYMBOLS:`<lfs_transp>`{=html} LIKE LINE OF s_transp.

-               <lfs_shortage> TYPE zsce_shortage_gt.

    "--\>Added by Rohit Srivastava 0n 24-04-2020. CONSTANTS:lc_i TYPE
    char2 VALUE '-I', lc_o TYPE char2 VALUE '-O', lc_i1 TYPE c VALUE
    'I', lc_eq TYPE char2 VALUE 'EQ'."--\>End of Changes

    DATA: lt_ref_ip TYPE TABLE OF lty_ref, lw_ref_ip TYPE lty_ref,
    lt_ref_op TYPE TABLE OF lty_ref, lw_ref_op TYPE lty_ref.

    REFRESH gt_final.

    IF s_date\[\] IS INITIAL. MESSAGE 'Date should not be initial'(021)
    TYPE 'S' DISPLAY LIKE 'E'. "#EC NOTEXT CLEAR:gv_flg. gv_flg = 'X'.
    EXIT.

-    LEAVE TO SCREEN sy-dynnr.

-     LEAVE TO SCREEN 0.

-    RETURN.

    ENDIF.

    LOOP AT s_transp ASSIGNING `<lfs_transp>`{=html}. CALL FUNCTION
    'CONVERSION_EXIT_ALPHA_INPUT' EXPORTING input =
    `<lfs_transp>`{=html}-low IMPORTING output =
    `<lfs_transp>`{=html}-low. ENDLOOP.

*Select * required to fetch all details IF p_petc = abap_true. IF
p_rsr_o = 'X'. " Outbound SELECT \* FROM zsce_shortage_gt INTO TABLE
gt_zsce_shortage_gt WHERE lifnr IN s_transp\[\] AND ro_outdate IN
s_date\[\] AND scrtype IN ('OBRO',' '). ELSEIF p_rsr_i = abap_true.
"Inbound SELECT \* FROM zsce_shortage_gt INTO TABLE gt_zsce_shortage_gt
WHERE lifnr IN s_transp\[\] AND ro_outdate IN s_date\[\] AND scrtype =
'INRO'. ELSE. SELECT \* FROM zsce_shortage_gt INTO TABLE
gt_zsce_shortage_gt WHERE lifnr IN s_transp\[\] AND ro_outdate IN
s_date\[\]. ENDIF. ELSE. SELECT \* FROM zsce_shortage_gt INTO TABLE
gt_zsce_shortage_gt WHERE lifnr IN s_transp\[\] AND ro_outdate IN
s_date\[\]. ENDIF.

    IF sy-subrc NE 0.
      MESSAGE 'No data found'(022) TYPE 'S' DISPLAY LIKE 'E'. "#EC NOTEXT

-    LEAVE TO SCREEN sy-dynnr.

-    RETURN.
        CLEAR:gv_flg. gv_flg = 'X'.
        EXIT.

    ELSE. IF p_cgr = abap_true. lw_chrg_code-sign = 'I'.
    lw_chrg_code-option = 'EQ'. lw_chrg_code-low = 'YGAS'. APPEND
    lw_chrg_code TO lt_chrg_code. CLEAR : lw_chrg_code-low.
    lw_chrg_code-low = 'YRAR'. APPEND lw_chrg_code TO lt_chrg_code.
    CLEAR : lw_chrg_code.

-      DELETE gt_zsce_shortage_gt  WHERE chrg_code NE 'YGAS'.
          DELETE gt_zsce_shortage_gt  WHERE chrg_code NOT IN lt_chrg_code.
          IF gt_zsce_shortage_gt IS INITIAL.
            MESSAGE 'No data found'(022) TYPE 'S' DISPLAY LIKE 'E'.
            CLEAR:gv_flg. gv_flg = 'X'.
            EXIT.
          ENDIF.
        ENDIF.

        "ADDED BY P10068208 CD 8053208 TR  RD2K9A3BNU

        IF p_ubil = abap_true.
          DELETE gt_zsce_shortage_gt  WHERE chrg_code NE 'YUNB'.
          IF gt_zsce_shortage_gt IS INITIAL.
            MESSAGE 'No data found'(022) TYPE 'S' DISPLAY LIKE 'E'.
            CLEAR:gv_flg. gv_flg = 'X'.
            EXIT.
          ENDIF.
        ENDIF.

        "ADDED BY P10068208 CD 8053208 TR  RD2K9A3BNU

        SORT gt_zsce_shortage_gt BY lifnr zzserv_plant.

    ENDIF.

    "@ fetch accounting no. if invoice already generated REFRESH
    lt_shortage . lt_shortage = gt_zsce_shortage_gt. SORT lt_shortage BY
    invoice1. DELETE lt_shortage WHERE invoice1 IS INITIAL. DELETE
    ADJACENT DUPLICATES FROM lt_shortage COMPARING invoice1. LOOP AT
    lt_shortage INTO lw_shortage. APPEND lw_shortage-invoice1 TO
    lt_xblnr. CLEAR lw_shortage. ENDLOOP. REFRESH lt_shortage.

    IF lt_xblnr IS NOT INITIAL. SELECT bukrs belnr gjahr xblnr FROM bkpf
    CLIENT SPECIFIED INTO TABLE lt_bkpf FOR ALL ENTRIES IN lt_xblnr
    WHERE mandt = sy-mandt AND xblnr = lt_xblnr-table_line AND blart =
    'RV'. "'AV'. IF sy-subrc EQ 0. SORT lt_bkpf BY xblnr. ENDIF. ENDIF.
    REFRESH lt_xblnr.

    "@ Fetch incoterm REFRESH lt_shortage. lt_shortage =
    gt_zsce_shortage_gt. SORT lt_shortage BY bill_doc_no. DELETE
    lt_shortage WHERE bill_doc_no IS INITIAL. DELETE ADJACENT DUPLICATES
    FROM lt_shortage COMPARING bill_doc_no. IF lt_shortage IS NOT
    INITIAL. SELECT vbeln inco1 FROM vbrk CLIENT SPECIFIED INTO TABLE
    lt_vbrk FOR ALL ENTRIES IN lt_shortage WHERE mandt = sy-mandt AND
    vbeln = lt_shortage-bill_doc_no. IF sy-subrc EQ 0. SORT lt_vbrk BY
    vbeln. ENDIF. ENDIF. REFRESH lt_shortage.

    "@ Consider only those shipment whose material group found IF
    s_mfgrp\[\] IS NOT INITIAL. CALL METHOD
    lcl_road_sr=\>filter_shipment( ). ENDIF.

    IF gt_zsce_shortage_gt IS INITIAL. MESSAGE 'No data found for given
    query'(023) TYPE 'S' DISPLAY LIKE 'E'. "#EC NOTEXT

-    LEAVE TO SCREEN sy-dynnr.

-    RETURN.
        CLEAR:gv_flg. gv_flg = 'X'.
        EXIT.

    ENDIF.

    " Build unique reference no = vendor + service Plant +
    date(month)+ScrollType SORT gt_zsce_shortage_gt BY lifnr tknum.
    REFRESH lt_ref.

    LOOP AT gt_zsce_shortage_gt INTO lw_shortage. lw_shortage_t = lw_shortage. AT END OF tknum. "#EC
    AT_LOOP_WH IF lw_shortage_t-zzserv_plant IS INITIAL. CONCATENATE:
    'Service plant not found for vendor:'(024) lw_shortage_t-lifnr"#EC
    NOTEXT INTO lw_ref-remarks SEPARATED BY space. lw_ref-indicator =
    abap_true. ENDIF.

          CALL FUNCTION 'CONVERSION_EXIT_ALPHA_OUTPUT'
            EXPORTING
              input  = lw_shortage_t-lifnr
            IMPORTING
              output = lw_shortage_t-lifnr.

          IF  p_petc = abap_true.
            "-->Added by Rohit Srivastava 0n 24-04-2020.
            "Scroll Type for Unique Reference Key
            IF p_rsr_o = abap_true.
              CONCATENATE: lw_shortage_t-lifnr '-' gc_ptc '-'  lw_shortage_t-zzserv_plant
                           '-' lw_shortage_t-ro_outdate+4(2) '-' lw_shortage_t-ro_outdate+0(4) lc_o
                           INTO lw_ref-unq_ref_no.

            ELSEIF p_rsr_i = abap_true.

              CONCATENATE: lw_shortage_t-lifnr '-' gc_ptc '-'  lw_shortage_t-zzserv_plant
                        '-' lw_shortage_t-ro_outdate+4(2) '-' lw_shortage_t-ro_outdate+0(4) lc_i
                        INTO lw_ref-unq_ref_no.
            ENDIF.
            "-->End of Changes
          ELSEIF p_rnm = abap_true.

            CONCATENATE: lw_shortage_t-lifnr '-' gc_rnm '-'  lw_shortage_t-zzserv_plant
                       '-' lw_shortage_t-ro_outdate+4(2) '-' lw_shortage_t-ro_outdate+0(4)
                       INTO lw_ref-unq_ref_no.
          ENDIF.

          CLEAR : lt_ref_ip,lt_ref_op.
          APPEND lw_ref TO lt_ref_ip.

          CALL FUNCTION 'Z_SCM_REF_CHECK'
            EXPORTING
              it_ref = lt_ref_ip
            IMPORTING
              et_ref = lt_ref_op.
          READ TABLE lt_ref_op INTO lw_ref_op INDEX 1.
          IF sy-subrc = 0.
            lw_ref-unq_ref_no = lw_ref_op-unq_ref_no.
          ENDIF.

          lw_ref-tknum = lw_shortage_t-tknum.
          APPEND lw_ref TO lt_ref.
          CLEAR lw_ref.
        ENDAT.
        CLEAR lw_shortage_t.

    ENDLOOP.

    SORT lt_ref BY tknum indicator.

    " Delete entries where unique_ref_no is initial before processing
    DELETE gt_zsce_shortage_gt WHERE unique_ref_no IS INITIAL.

    IF lt_ref IS NOT INITIAL. LOOP AT gt_zsce_shortage_gt INTO
    lw_shortage_t . MOVE-CORRESPONDING lw_shortage_t TO lw_final. READ
    TABLE lt_ref INTO lw_ref WITH KEY tknum = lw_shortage_t-tknum
    indicator = abap_false BINARY SEARCH. IF sy-subrc EQ 0.
    lw_final-unique_ref_no = lw_ref-unq_ref_no. ENDIF.

          READ TABLE lt_bkpf INTO lw_bkpf WITH KEY xblnr = lw_shortage_t-invoice1 BINARY SEARCH.
          IF sy-subrc EQ 0.
            lw_final-account_doc1 = lw_bkpf-belnr.
          ENDIF.

          READ TABLE lt_vbrk INTO lw_vbrk WITH KEY vbeln = lw_shortage_t-bill_doc_no BINARY SEARCH.
          IF sy-subrc EQ 0.
            lw_final-incoterm = lw_vbrk-inco1.
          ENDIF.

          lw_final-status = abap_true.
          APPEND lw_final TO gt_final.
          CLEAR lw_final.
        ENDLOOP.

    ELSE. LOOP AT gt_zsce_shortage_gt INTO lw_shortage_t .
    MOVE-CORRESPONDING lw_shortage_t TO lw_final.

          READ TABLE lt_bkpf INTO lw_bkpf WITH KEY xblnr = lw_shortage_t-invoice1 BINARY SEARCH.
          IF sy-subrc EQ 0.
            lw_final-account_doc1 = lw_bkpf-belnr.
          ENDIF.

          READ TABLE lt_vbrk INTO lw_vbrk WITH KEY vbeln = lw_shortage_t-bill_doc_no BINARY SEARCH.
          IF sy-subrc EQ 0.
            lw_final-incoterm = lw_vbrk-inco1.
          ENDIF.

          APPEND lw_final TO gt_final.
          CLEAR lw_final.
        ENDLOOP.

    ENDIF.

    SORT gt_final BY status.

    IF gt_final IS NOT INITIAL.

        SELECT lifnr name1 FROM lfa1
            INTO TABLE lt_lfa1 FOR
           ALL ENTRIES IN  gt_final
           WHERE lifnr = gt_final-lifnr.
        IF sy-subrc = 0.
          SORT lt_lfa1 BY lifnr.
        ENDIF.

        CLEAR:gt_final_temp.
        gt_final_temp = gt_final.
        SORT gt_final_temp BY chrg_code.
        DELETE gt_final_temp WHERE chrg_code IS INITIAL.
        DELETE ADJACENT DUPLICATES FROM gt_final_temp COMPARING chrg_code.

        IF  gt_final_temp  IS NOT INITIAL.

          SELECT spras
                 kvewe
                 kappl
                 kschl
                 vtext
                 FROM t685t
                 INTO TABLE gt_t685t
                 FOR ALL ENTRIES IN gt_final_temp
                 WHERE  spras = sy-langu
                 AND  kvewe = 'A'
                 AND  kappl = 'F'
                 AND  kschl = gt_final_temp-chrg_code.
          IF sy-subrc = 0.
            SORT  gt_t685t BY  kschl.
          ENDIF.

          SELECT  name
                  numb
                  kschl
                  remarks
                  FROM zlog_stlmntvr
                  INTO TABLE gt_cond_desc
                  WHERE name = 'ZSCE_LD_CONDITIONS_DESC'
                  AND   active = abap_true.
          IF sy-subrc = 0.
            SORT gt_cond_desc BY kschl.
          ENDIF.

        ENDIF.

        LOOP AT gt_final ASSIGNING <lfs_final>.
          READ TABLE lt_lfa1 INTO lw_lfa1 WITH KEY lifnr = <lfs_final>-lifnr BINARY SEARCH.
          IF sy-subrc = 0.
            <lfs_final>-name1 = lw_lfa1-name1.
          ENDIF.
          READ TABLE gt_t685t INTO gw_t685t WITH KEY kschl = <lfs_final>-chrg_code BINARY SEARCH.
          IF sy-subrc = 0.
            <lfs_final>-vtext = gw_t685t-vtext.
          ELSE.
            READ TABLE gt_cond_desc INTO gw_cond_desc WITH KEY kschl = <lfs_final>-chrg_code BINARY SEARCH.
            IF sy-subrc = 0.
              <lfs_final>-vtext = gw_cond_desc-remarks.
            ENDIF.
          ENDIF.
          CLEAR:lw_final.
        ENDLOOP.

    ENDIF.

    "@ Update unique ref no. LOOP AT gt_final INTO lw_final WHERE status
    = abap_true. IF lw_final-unique_ref_no IS NOT INITIAL. UPDATE
    zsce_shortage_gt SET unique_ref_no = lw_final-unique_ref_no WHERE
    lifnr = lw_final-lifnr AND tknum = lw_final-tknum AND vbeln =
    lw_final-vbeln AND bill_doc_no = lw_final-bill_doc_no. IF sy-subrc
    EQ 0. lw_flag = abap_true. ENDIF. ENDIF. ENDLOOP.

    IF lw_flag = abap_true. COMMIT WORK. CLEAR lw_flag. ENDIF.

    IF gt_final\[\] IS INITIAL. MESSAGE 'No data found'(022) TYPE 'S'
    DISPLAY LIKE 'E'. "#EC NOTEXT CLEAR:gv_flg. gv_flg = 'X'. EXIT.
    ENDIF.

    ENDMETHOD. "road_sr_get_data METHOD road_sr_get_jio_data.

    TYPES: BEGIN OF lty_ref, tknum TYPE tknum, unq_ref_no TYPE
    zunq_ref_no, remarks TYPE z1remark, indicator TYPE char1, END OF
    lty_ref,

              BEGIN OF lty_bkpf,
              bukrs TYPE bukrs,
              belnr TYPE belnr_d,
              gjahr TYPE gjahr,
              xblnr TYPE xblnr1,
              END OF lty_bkpf,

              BEGIN OF lty_vbrk,
              vbeln TYPE vbeln_vf,
              inco1 TYPE inco1,
              END OF lty_vbrk,

              BEGIN OF lty_kna1,
              kunnr TYPE kunnr,
              name1 TYPE name1_gp,
              END OF   lty_kna1,

              BEGIN OF lty_lfa1,
              lifnr  TYPE lifnr,
              name1 TYPE name1_gp,
              END OF   lty_lfa1.

    DATA: lt_xblnr TYPE TABLE OF xblnr1, lt_shortage TYPE TABLE OF
    zsce_shortage_gt, lt_ref TYPE TABLE OF lty_ref, lt_bkpf TYPE TABLE
    OF lty_bkpf, lt_vbrk TYPE TABLE OF lty_vbrk, lw_shortage TYPE
    zsce_shortage_gt,

-        lv_net_val    TYPE          netwr_fp,
            lw_vbrk       TYPE          lty_vbrk,
            lw_shortage_t TYPE          zsce_shortage_gt,

-        lv_tabix      TYPE          sy-tabix,
            lw_bkpf       TYPE          lty_bkpf,
            lw_ref        TYPE          lty_ref,
            lw_final      TYPE          lty_final,
            lw_flag       TYPE          char1,
            lt_kna1     TYPE TABLE OF lty_kna1,
            lw_kna1     TYPE TABLE OF lty_kna1,
            lt_lfa1     TYPE TABLE OF lty_lfa1,
            lw_lfa1     TYPE          lty_lfa1,
            lt_business  TYPE RANGE OF zsce_business,
            lw_business  LIKE LINE OF lt_business,
            lt_chrg_code TYPE RANGE OF kschl,
            lw_chrg_code LIKE LINE  OF lt_chrg_code.

    FIELD-SYMBOLS:`<lfs_transp>`{=html} LIKE LINE OF s_transp.

-               <lfs_shortage> TYPE zsce_shortage_gt.

    "--\>Added by Rohit Srivastava 0n 24-04-2020. CONSTANTS:lc_i TYPE
    char2 VALUE '-I', lc_o TYPE char2 VALUE '-O', lc_u TYPE char2 VALUE
    '-U', lc_g TYPE char2 VALUE '-G', lc_j TYPE char2 VALUE '-J', lc_i1
    TYPE c VALUE 'I', lc_eq TYPE char2 VALUE 'EQ'."--\>End of Changes

    DATA: lt_ref_ip TYPE TABLE OF lty_ref, lw_ref_ip TYPE lty_ref,
    lt_ref_op TYPE TABLE OF lty_ref, lw_ref_op TYPE lty_ref.

    REFRESH gt_final.

    IF s_date\[\] IS INITIAL. MESSAGE 'Date should not be initial'(021)
    TYPE 'S' DISPLAY LIKE 'E'. "#EC NOTEXT CLEAR:gv_flg. gv_flg = 'X'.
    EXIT.

-    LEAVE TO SCREEN sy-dynnr.

-     LEAVE TO SCREEN 0.

-    RETURN.

    ENDIF.

    LOOP AT s_transp ASSIGNING `<lfs_transp>`{=html}. CALL FUNCTION
    'CONVERSION_EXIT_ALPHA_INPUT' EXPORTING input =
    `<lfs_transp>`{=html}-low IMPORTING output =
    `<lfs_transp>`{=html}-low. ENDLOOP.

*Select * required to fetch all details \* IF p_petc = abap_true. \* IF
p_rsr_o = 'X'. " Outbound \* SELECT \* FROM zsce_shortage_gt \* INTO
TABLE gt_zsce_shortage_gt \* WHERE lifnr IN s_transp\[\] \* AND
ro_outdate IN s_date\[\] \* AND scrtype IN ('OBRO',' '). \* ELSEIF
p_rsr_i = abap_true. "Inbound \* SELECT \* FROM zsce_shortage_gt \* INTO
TABLE gt_zsce_shortage_gt \* WHERE lifnr IN s_transp\[\] \* AND
ro_outdate IN s_date\[\] \* AND scrtype = 'INRO'. \* ELSE. \*\*
commented by Rahul Lal CD CD 8053208 \* SELECT SINGLE active \* FROM
zlog_stlmntvr CLIENT SPECIFIED \* INTO lw_active \* WHERE mandt =
sy-mandt \* AND name = 'ZSCM_LD_GAS_ACTIVE' \* AND active = abap_true.
\* IF sy-subrc = 0. \*\* commented by Rahul Lal CD CD 8053208 \*\*
SELECT \* FROM zsce_shortage_gt \*\* INTO TABLE gt_zsce_shortage_gt \*\*
WHERE lifnr IN s_transp\[\] \*\* AND ro_outdate IN s_date\[\]. \*\*
commented by Rahul Lal CD CD 8053208 \*\* ELSE. \*\* MESSAGE 'LD
Dashboard for Gas is not active'(079) TYPE 'S' DISPLAY LIKE 'E'."#EC
NOTEXT \*\* CLEAR:gv_flg. gv_flg = 'X'. \*\* EXIT. \*\* ENDIF. \*\*
commented by Rahul Lal CD CD 8053208 \*\* ENDIF. \* ELSE. SELECT \* FROM
zsce_shortage_gt INTO TABLE gt_zsce_shortage_gt WHERE lifnr IN
s_transp\[\] AND ro_outdate IN s_date\[\]. \* ENDIF.

    IF sy-subrc NE 0.
      MESSAGE 'No data found'(022) TYPE 'S' DISPLAY LIKE 'E'. "#EC NOTEXT

-    LEAVE TO SCREEN sy-dynnr.

-    RETURN.
        CLEAR:gv_flg. gv_flg = 'X'.
        EXIT.

    ELSE. \*\* IF p_cgr = abap_true. lw_business-sign = 'I'.
    lw_business-option = 'EQ'. lw_business-low = 'RJIL'. APPEND
    lw_business TO lt_business. CLEAR : lw_business-low. lw_business-low
    = 'JIO'. APPEND lw_business TO lt_business. CLEAR : lw_business. **
    **\* DELETE gt_zsce_shortage_gt WHERE chrg_code NE 'YGAS'. \*\*
    DELETE gt_zsce_shortage_gt WHERE chrg_code NOT IN lt_chrg_code. \*\*
    IF gt_zsce_shortage_gt IS INITIAL. \*\* MESSAGE 'No data found'(022)
    TYPE 'S' DISPLAY LIKE 'E'. \*\* CLEAR:gv_flg. gv_flg = 'X'. \*\*
    EXIT. \*\* ENDIF. \*\* ENDIF. "ADDED BY P10068208 CD 8053208 TR
    RD2K9A3BNU IF p_jiob = abap_true. DELETE gt_zsce_shortage_gt WHERE
    business NOT IN lt_business. DELETE gt_zsce_shortage_gt WHERE
    chrg_code = 'YJUB'."Filter Out Jio unbilled shipments DELETE
    gt_zsce_shortage_gt WHERE chrg_code = 'YJIN'. "Filter Out Jio
    insurance recovery shipments ELSEIF p_jioub = abap_true. DELETE
    gt_zsce_shortage_gt WHERE business NOT IN lt_business. DELETE
    gt_zsce_shortage_gt WHERE chrg_code NE 'YJUB'. ELSEIF p_jinsu =
    abap_true. DELETE gt_zsce_shortage_gt WHERE business NOT IN
    lt_business. DELETE gt_zsce_shortage_gt WHERE chrg_code NE 'YJIN'.
    ENDIF.

        IF gt_zsce_shortage_gt IS INITIAL.
          MESSAGE 'No data found'(022) TYPE 'S' DISPLAY LIKE 'E'.
          CLEAR:gv_flg. gv_flg = 'X'.
          EXIT.
        ENDIF.

-    ENDIF.
        "ADDED BY P10068208 CD 8053208 TR  RD2K9A3BNU
        "ADDED BY Rahul Lal CD 8053208 TR  RD2K9A3BNU

-    IF p_rsr_o = abap_true OR p_rsr_i = abap_true.

-      DELETE gt_zsce_shortage_gt  WHERE chrg_code EQ 'YUNB'.

-      DELETE gt_zsce_shortage_gt  WHERE chrg_code EQ 'YGAS'.

-      DELETE gt_zsce_shortage_gt  WHERE chrg_code EQ 'YRAR'.

-      IF gt_zsce_shortage_gt IS INITIAL.

-        MESSAGE 'No data found'(022) TYPE 'S' DISPLAY LIKE 'E'.

-        CLEAR:gv_flg. gv_flg = 'X'.

-        EXIT.

-      ENDIF.

-    ENDIF.
        "ADDED BY Rahul Lal CD 8053208 TR  RD2K9A3BNU
        SORT gt_zsce_shortage_gt BY lifnr zzserv_plant.

    ENDIF.

    "@ fetch accounting no. if invoice already generated REFRESH
    lt_shortage . lt_shortage = gt_zsce_shortage_gt. SORT lt_shortage BY
    invoice1. DELETE lt_shortage WHERE invoice1 IS INITIAL. DELETE
    ADJACENT DUPLICATES FROM lt_shortage COMPARING invoice1. LOOP AT
    lt_shortage INTO lw_shortage. APPEND lw_shortage-invoice1 TO
    lt_xblnr. CLEAR lw_shortage. ENDLOOP. REFRESH lt_shortage.

    IF lt_xblnr IS NOT INITIAL. SELECT bukrs belnr gjahr xblnr FROM bkpf
    CLIENT SPECIFIED INTO TABLE lt_bkpf FOR ALL ENTRIES IN lt_xblnr
    WHERE mandt = sy-mandt AND xblnr = lt_xblnr-table_line AND blart =
    'RV'. "'AV'. IF sy-subrc EQ 0. SORT lt_bkpf BY xblnr. ENDIF. ENDIF.
    REFRESH lt_xblnr.

    "@ Fetch incoterm

-   CLEAR:gt_tknum,gt_data,gt_tknum_scr.

-   LOOP AT gt_zsce_shortage_gt INTO gw_zsce_shortage_gt.

-    gw_tknum = gw_zsce_shortage_gt-tknum.

-    APPEND gw_tknum TO  gt_tknum.

-   

-    gw_tknum_scr-tknum = gw_zsce_shortage_gt-tknum.

-    gw_tknum_scr-scrtype = gw_zsce_shortage_gt-scrtype.

-    APPEND gw_tknum_scr TO  gt_tknum_scr.

-    CLEAR:gw_tknum,gw_zsce_shortage_gt,gw_tknum_scr.

-   ENDLOOP.

-   IF gt_tknum IS NOT INITIAL.

-    lcl_road_sr=>get_crosserver_data( ).

-   ENDIF.

```{=html}
<!-- -->
```
    REFRESH lt_shortage.

-   lt_shortage = gt_zsce_shortage_gt.

-   SORT lt_shortage BY bill_doc_no.

-   DELETE lt_shortage WHERE bill_doc_no IS INITIAL.

-   DELETE ADJACENT DUPLICATES FROM lt_shortage COMPARING bill_doc_no.

-   IF lt_shortage IS NOT INITIAL.

-    SELECT vbeln inco1

-      FROM vbrk CLIENT SPECIFIED

-      INTO TABLE lt_vbrk

-      FOR ALL ENTRIES IN lt_shortage

-      WHERE mandt = sy-mandt

-      AND   vbeln = lt_shortage-bill_doc_no.

-    IF sy-subrc EQ 0.

-      SORT lt_vbrk BY vbeln.

-    ENDIF.

-   ENDIF.

-   REFRESH lt_shortage.

```{=html}
<!-- -->
```
    "@ Consider only those shipment whose material group found
    IF s_mfgrp[] IS NOT INITIAL.
      CALL METHOD lcl_road_sr=>filter_qwik_shipment( ).
    ENDIF.

    IF gt_zsce_shortage_gt IS INITIAL.
      MESSAGE 'No data found for given query'(023) TYPE 'S' DISPLAY LIKE 'E'. "#EC NOTEXT

-    LEAVE TO SCREEN sy-dynnr.

-    RETURN.
        CLEAR:gv_flg. gv_flg = 'X'.
        EXIT.

    ENDIF.

    " Build unique reference no = vendor + service Plant +
    date(month)+ScrollType SORT gt_zsce_shortage_gt BY lifnr tknum.
    REFRESH lt_ref.

    LOOP AT gt_zsce_shortage_gt INTO lw_shortage. lw_shortage_t = lw_shortage. AT END OF tknum. "#EC
    AT_LOOP_WH IF lw_shortage_t-zzserv_plant IS INITIAL. CONCATENATE:
    'Service plant not found for vendor:'(024) lw_shortage_t-lifnr"#EC
    NOTEXT INTO lw_ref-remarks SEPARATED BY space. lw_ref-indicator =
    abap_true. ENDIF.

          CALL FUNCTION 'CONVERSION_EXIT_ALPHA_OUTPUT'
            EXPORTING
              input  = lw_shortage_t-lifnr
            IMPORTING
              output = lw_shortage_t-lifnr.

          IF  p_petc = abap_true.

            IF p_rsr_o = abap_true.
              CONCATENATE: lw_shortage_t-lifnr '-' gc_ptc '-'  lw_shortage_t-zzserv_plant
                           '-' lw_shortage_t-ro_outdate+4(2) '-' lw_shortage_t-ro_outdate+0(4) lc_o
                           INTO lw_ref-unq_ref_no.

            ELSEIF p_rsr_i = abap_true.

              CONCATENATE: lw_shortage_t-lifnr '-' gc_ptc '-'  lw_shortage_t-zzserv_plant
                        '-' lw_shortage_t-ro_outdate+4(2) '-' lw_shortage_t-ro_outdate+0(4) lc_i
                        INTO lw_ref-unq_ref_no.

    \*\* BOC added by Rahul Lal CD CD 8053208 ELSEIF p_ubil = abap_true.
    CONCATENATE: lw_shortage_t-lifnr '-' gc_ptc '-'
    lw_shortage_t-zzserv_plant '-' lw_shortage_t-ro_outdate+4(2) '-'
    lw_shortage_t-ro_outdate+0(4) lc_u INTO lw_ref-unq_ref_no. \*\* EOC
    added by Rahul Lal CD CD 8053208 ELSEIF p_cgr = abap_true.
    CONCATENATE: lw_shortage_t-lifnr '-' gc_ptc '-'
    lw_shortage_t-zzserv_plant '-' lw_shortage_t-ro_outdate+4(2) '-'
    lw_shortage_t-ro_outdate+0(4) lc_g INTO lw_ref-unq_ref_no. ENDIF.

\*\* ELSEIF p_jio = abap_true. \*\* CONCATENATE: lw_shortage_t-lifnr '-'
gc_ptc '-' lw_shortage_t-zzserv_plant \*\* '-'
lw_shortage_t-ro_outdate+4(2) '-' lw_shortage_t-ro_outdate+0(4) lc_j
\*\* INTO lw_ref-unq_ref_no. \*\* ENDIF.

        ELSEIF p_rnm = abap_true.

          CONCATENATE: lw_shortage_t-lifnr '-' gc_rnm '-'  lw_shortage_t-zzserv_plant
                     '-' lw_shortage_t-ro_outdate+4(2) '-' lw_shortage_t-ro_outdate+0(4)
                     INTO lw_ref-unq_ref_no.
        ELSEIF p_jio = abap_true.
          CONCATENATE: lw_shortage_t-lifnr '-' gc_ptc '-'  lw_shortage_t-zzserv_plant
                   '-' lw_shortage_t-ro_outdate+4(2) '-' lw_shortage_t-ro_outdate+0(4) lc_j
                   INTO lw_ref-unq_ref_no.
        ENDIF.
        CLEAR : lt_ref_ip,lt_ref_op.
        APPEND lw_ref TO lt_ref_ip.

        CALL FUNCTION 'Z_SCM_REF_CHECK'
          EXPORTING
            it_ref = lt_ref_ip
          IMPORTING
            et_ref = lt_ref_op.
        READ TABLE lt_ref_op INTO lw_ref_op INDEX 1.
        IF sy-subrc = 0.
          lw_ref-unq_ref_no = lw_ref_op-unq_ref_no.
        ENDIF.

        lw_ref-tknum = lw_shortage_t-tknum.
        APPEND lw_ref TO lt_ref.
        CLEAR lw_ref.
      ENDAT.
      CLEAR lw_shortage_t.
    ENDLOOP.

    SORT lt_ref BY tknum indicator.
    SORT gt_data BY tknum.

    IF lt_ref IS NOT INITIAL.
      LOOP AT gt_zsce_shortage_gt INTO lw_shortage_t .
        MOVE-CORRESPONDING lw_shortage_t TO lw_final.
        READ TABLE lt_ref INTO lw_ref WITH KEY tknum = lw_shortage_t-tknum
                                               indicator = abap_false BINARY SEARCH.
        IF sy-subrc EQ 0.
          lw_final-unique_ref_no = lw_ref-unq_ref_no.
        ENDIF.

        READ TABLE lt_bkpf INTO lw_bkpf WITH KEY xblnr = lw_shortage_t-invoice1 BINARY SEARCH.
        IF sy-subrc EQ 0.
          lw_final-account_doc1 = lw_bkpf-belnr.
        ENDIF.

-      READ TABLE gt_data INTO gw_data WITH KEY tknum = lw_shortage_t-tknum BINARY SEARCH.
          READ TABLE lt_vbrk INTO lw_vbrk WITH KEY vbeln = lw_shortage_t-bill_doc_no BINARY SEARCH.
          IF sy-subrc EQ 0.
            lw_final-incoterm = lw_vbrk-inco1.

-        lw_final-bukrs = gw_data-bukrs.
          ENDIF.

          lw_final-status = abap_true.
          APPEND lw_final TO gt_final.
          CLEAR lw_final.
        ENDLOOP.

    ELSE. LOOP AT gt_zsce_shortage_gt INTO lw_shortage_t .
    MOVE-CORRESPONDING lw_shortage_t TO lw_final.

          READ TABLE lt_bkpf INTO lw_bkpf WITH KEY xblnr = lw_shortage_t-invoice1 BINARY SEARCH.
          IF sy-subrc EQ 0.
            lw_final-account_doc1 = lw_bkpf-belnr.
          ENDIF.

          READ TABLE lt_vbrk INTO lw_vbrk WITH KEY vbeln = lw_shortage_t-bill_doc_no BINARY SEARCH.
          IF sy-subrc EQ 0.
            lw_final-incoterm = lw_vbrk-inco1.
          ENDIF.

-      READ TABLE gt_data INTO gw_data WITH KEY tknum = lw_shortage_t-tknum BINARY SEARCH.

-      IF sy-subrc EQ 0.

-        lw_final-incoterm = gw_data-inco1.

-        lw_final-bukrs = gw_data-bukrs.

-      ENDIF.

          APPEND lw_final TO gt_final.
          CLEAR :lw_final,gw_data.
        ENDLOOP.

    ENDIF.

    SORT gt_final BY lifnr. IF gt_final IS NOT INITIAL.

        SELECT lifnr name1 FROM lfa1
            INTO TABLE lt_lfa1 FOR
           ALL ENTRIES IN  gt_final
           WHERE lifnr = gt_final-lifnr.
        IF sy-subrc = 0.
          SORT lt_lfa1 BY lifnr.
        ENDIF.

        SORT gt_final BY status.
        CLEAR:gt_final_temp.
        gt_final_temp = gt_final.
        SORT gt_final_temp BY chrg_code.
        DELETE gt_final_temp WHERE chrg_code IS INITIAL.
        DELETE ADJACENT DUPLICATES FROM gt_final_temp COMPARING chrg_code.

        IF  gt_final_temp  IS NOT INITIAL.

          SELECT spras
                 kvewe
                 kappl
                 kschl
                 vtext
                 FROM t685t
                 INTO TABLE gt_t685t
                 FOR ALL ENTRIES IN gt_final_temp
                 WHERE  spras = sy-langu
                 AND  kvewe = 'A'
                 AND  kappl = 'F'
                 AND  kschl = gt_final_temp-chrg_code.
          IF sy-subrc = 0.
            SORT  gt_t685t BY  kschl.
          ENDIF.

          SELECT  name
                  numb
                  kschl
                  remarks
                  FROM zlog_stlmntvr
                  INTO TABLE gt_cond_desc
                  WHERE name = 'ZSCE_LD_CONDITIONS_DESC'
                  AND   active = abap_true.
          IF sy-subrc = 0.
            SORT gt_cond_desc BY kschl.
          ENDIF.

        ENDIF.

        LOOP AT gt_final ASSIGNING <lfs_final>.
          READ TABLE lt_lfa1 INTO lw_lfa1 WITH KEY lifnr = <lfs_final>-lifnr BINARY SEARCH.
          IF sy-subrc = 0.
            <lfs_final>-name1 = lw_lfa1-name1.
          ENDIF.

          READ TABLE gt_t685t INTO gw_t685t WITH KEY kschl = <lfs_final>-chrg_code BINARY SEARCH.
          IF sy-subrc NE 0.
            READ TABLE gt_cond_desc INTO gw_cond_desc WITH KEY kschl = <lfs_final>-chrg_code BINARY SEARCH.
            IF sy-subrc = 0.
              <lfs_final>-vtext = gw_cond_desc-remarks.
            ENDIF.
          ELSE.
            <lfs_final>-vtext = gw_t685t-vtext.
          ENDIF.

-      ELSE

-      ELSEIF <lfs_final>-chrg_code = 'YGAS'.

-        <lfs_final>-vtext = 'Gas Shrtg Recovery'(078).

    \*\*\* added by Rahul Lal CD CD 8053208

-      ELSEIF <lfs_final>-chrg_code = 'YRAR'.

-        <lfs_final>-vtext = 'RARFS Recovery'(082).

-      ELSEIF <lfs_final>-chrg_code = 'YUNB'.

-        <lfs_final>-vtext = 'Unbill Shrtg Recovery'(083).

    \*\* added by Rahul Lal CD CD 8053208

-      ENDIF.
          CLEAR:lw_final.
        ENDLOOP.

    ENDIF.

    "@ Update unique ref no. LOOP AT gt_final INTO lw_final WHERE status
    = abap_true. IF lw_final-unique_ref_no IS NOT INITIAL. UPDATE
    zsce_shortage_gt SET unique_ref_no = lw_final-unique_ref_no WHERE
    lifnr = lw_final-lifnr AND tknum = lw_final-tknum AND vbeln =
    lw_final-vbeln AND bill_doc_no = lw_final-bill_doc_no AND chrg_code
    = lw_final-chrg_code. IF sy-subrc EQ 0. lw_flag = abap_true. ENDIF.
    ENDIF. ENDLOOP.

    IF lw_flag = abap_true. COMMIT WORK. CLEAR lw_flag. ENDIF.

    IF gt_final\[\] IS INITIAL. MESSAGE 'No data found'(022) TYPE 'S'
    DISPLAY LIKE 'E'. "#EC NOTEXT CLEAR:gv_flg. gv_flg = 'X'. EXIT.
    ENDIF.

    ENDMETHOD. "road_sr_get_jio_data METHOD get_mfgrp.

    TYPES:BEGIN OF lty_exec_var, name TYPE rvari_vnam, numb TYPE
    tvarv_numb, shtyp TYPE shtyp, shtype TYPE oig_tdstyp, mfrgr TYPE
    mfrgr, active TYPE zactive_flag, END OF lty_exec_var.

    DATA: lt_exec_var TYPE TABLE OF lty_exec_var, lw_exec_var TYPE
    lty_exec_var.

    CONSTANTS:lc_ld_dash_comm_mfrgr_seper TYPE rvari_vnam VALUE
    'ZSCM_LD_DASH_COMM_MFRGR_SEPER'.

    SELECT name numb shtyp shtype mfrgr active FROM zlog_exec_var CLIENT
    SPECIFIED INTO TABLE lt_exec_var WHERE mandt = sy-mandt AND name =
    lc_ld_dash_comm_mfrgr_seper AND active = abap_true. IF sy-subrc = 0.
    SORT lt_exec_var BY name.

        LOOP AT lt_exec_var INTO lw_exec_var.
          s_mfgrp-low = lw_exec_var-mfrgr.
          s_mfgrp-option = 'EQ'.
          s_mfgrp-sign = 'I'.
          APPEND s_mfgrp TO  s_mfgrp[].
          CLEAR:lw_exec_var.
        ENDLOOP.

    ENDIF.

    ENDMETHOD. "get_mfgrp METHOD road_sr_get_crm_data.

    TYPES: BEGIN OF lty_ref, tknum TYPE tknum, unq_ref_no TYPE
    zunq_ref_no, remarks TYPE z1remark, indicator TYPE char1, END OF
    lty_ref,

              BEGIN OF lty_bkpf,
              bukrs TYPE bukrs,
              belnr TYPE belnr_d,
              gjahr TYPE gjahr,
              xblnr TYPE xblnr1,
              END OF lty_bkpf,

              BEGIN OF lty_vbrk,
              vbeln TYPE vbeln_vf,
              inco1 TYPE inco1,
              END OF lty_vbrk,

              BEGIN OF lty_kna1,
              kunnr TYPE kunnr,
              name1 TYPE name1_gp,
              END OF   lty_kna1,

              BEGIN OF lty_lfa1,
              lifnr  TYPE lifnr,
              name1 TYPE name1_gp,
              END OF   lty_lfa1.

    DATA: lt_xblnr TYPE TABLE OF xblnr1, lt_shortage TYPE TABLE OF
    zsce_shortage_gt, lt_ref TYPE TABLE OF lty_ref, lt_bkpf TYPE TABLE
    OF lty_bkpf, lt_vbrk TYPE TABLE OF lty_vbrk, lw_shortage TYPE
    zsce_shortage_gt,

-        lv_net_val    TYPE          netwr_fp,
            lw_vbrk       TYPE          lty_vbrk,
            lw_shortage_t TYPE          zsce_shortage_gt,

-        lv_tabix      TYPE          sy-tabix,
            lw_bkpf       TYPE          lty_bkpf,
            lw_ref        TYPE          lty_ref,
            lw_final      TYPE          lty_final,
            lw_flag       TYPE          char1,
            lt_kna1     TYPE TABLE OF lty_kna1,
            lw_kna1     TYPE TABLE OF lty_kna1,
            lt_lfa1     TYPE TABLE OF lty_lfa1,
            lw_lfa1     TYPE          lty_lfa1,
            lt_chrg_code TYPE RANGE OF kschl,
            lw_chrg_code LIKE LINE  OF lt_chrg_code.

    FIELD-SYMBOLS:`<lfs_transp>`{=html} LIKE LINE OF s_transp.

-               <lfs_shortage> TYPE zsce_shortage_gt.

    "--\>Added by Rohit Srivastava 0n 24-04-2020. CONSTANTS:lc_i TYPE
    char2 VALUE '-I', lc_o TYPE char2 VALUE '-O', lc_u TYPE char2 VALUE
    '-U', lc_g TYPE char2 VALUE '-G', lc_j TYPE char2 VALUE '-J', lc_i1
    TYPE c VALUE 'I', lc_eq TYPE char2 VALUE 'EQ'."--\>End of Changes

    DATA: lt_ref_ip TYPE TABLE OF lty_ref, lw_ref_ip TYPE lty_ref,
    lt_ref_op TYPE TABLE OF lty_ref, lw_ref_op TYPE lty_ref.

    REFRESH gt_final.

    IF s_date\[\] IS INITIAL. MESSAGE 'Date should not be initial'(021)
    TYPE 'S' DISPLAY LIKE 'E'. "#EC NOTEXT CLEAR:gv_flg. gv_flg = 'X'.
    EXIT.

-    LEAVE TO SCREEN sy-dynnr.

-     LEAVE TO SCREEN 0.

-    RETURN.

    ENDIF.

    LOOP AT s_transp ASSIGNING `<lfs_transp>`{=html}. CALL FUNCTION
    'CONVERSION_EXIT_ALPHA_INPUT' EXPORTING input =
    `<lfs_transp>`{=html}-low IMPORTING output =
    `<lfs_transp>`{=html}-low. ENDLOOP.

*Select * required to fetch all details \* IF p_petc = abap_true. \* IF
p_rsr_o = 'X'. " Outbound \* SELECT \* FROM zsce_shortage_gt \* INTO
TABLE gt_zsce_shortage_gt \* WHERE lifnr IN s_transp\[\] \* AND
ro_outdate IN s_date\[\] \* AND scrtype IN ('OBRO',' '). \* ELSEIF
p_rsr_i = abap_true. "Inbound \* SELECT \* FROM zsce_shortage_gt \* INTO
TABLE gt_zsce_shortage_gt \* WHERE lifnr IN s_transp\[\] \* AND
ro_outdate IN s_date\[\] \* AND scrtype = 'INRO'. \* ELSE. \*\*
commented by Rahul Lal CD CD 8053208 \* SELECT SINGLE active \* FROM
zlog_stlmntvr CLIENT SPECIFIED \* INTO lw_active \* WHERE mandt =
sy-mandt \* AND name = 'ZSCM_LD_GAS_ACTIVE' \* AND active = abap_true.
\* IF sy-subrc = 0. \*\* commented by Rahul Lal CD CD 8053208 SELECT \*
FROM zsce_shortage_gt INTO TABLE gt_zsce_shortage_gt WHERE lifnr IN
s_transp\[\] AND ro_outdate IN s_date\[\]. \*\* commented by Rahul Lal
CD CD 8053208 \* ELSE. \* MESSAGE 'LD Dashboard for Gas is not
active'(079) TYPE 'S' DISPLAY LIKE 'E'."#EC NOTEXT \* CLEAR:gv_flg.
gv_flg = 'X'. \* EXIT. \* ENDIF. \*\* commented by Rahul Lal CD CD
8053208 \* ENDIF. \* ELSE. \* SELECT \* FROM zsce_shortage_gt \* INTO
TABLE gt_zsce_shortage_gt \* WHERE lifnr IN s_transp\[\] \* AND
ro_outdate IN s_date\[\]. \* ENDIF.

    IF sy-subrc NE 0.
      MESSAGE 'No data found'(022) TYPE 'S' DISPLAY LIKE 'E'. "#EC NOTEXT

-    LEAVE TO SCREEN sy-dynnr.

-    RETURN.
        CLEAR:gv_flg. gv_flg = 'X'.
        EXIT.

    ELSE. \*\* IF p_cgr = abap_true. \*\* lw_chrg_code-sign = 'I'. \*\*
    lw_chrg_code-option = 'EQ'. \*\* lw_chrg_code-low = 'YGAS'. \*\*
    APPEND lw_chrg_code TO lt_chrg_code. \*\* CLEAR : lw_chrg_code-low.
    \*\* lw_chrg_code-low = 'YRAR'. \*\* APPEND lw_chrg_code TO
    lt_chrg_code. \*\* CLEAR : lw_chrg_code. ** ** DELETE
    gt_zsce_shortage_gt WHERE chrg_code NE 'YGAS'. \*\* DELETE
    gt_zsce_shortage_gt WHERE chrg_code NOT IN lt_chrg_code. \*\* IF
    gt_zsce_shortage_gt IS INITIAL. \*\* MESSAGE 'No data found'(022)
    TYPE 'S' DISPLAY LIKE 'E'. \*\* CLEAR:gv_flg. gv_flg = 'X'. \*\*
    EXIT. \*\* ENDIF. \*\* ENDIF. "ADDED BY P10068208 CD 8053208 TR
    RD2K9A3BNU IF p_crm = abap_true. DELETE gt_zsce_shortage_gt WHERE
    chrg_code NE 'YCRM'. IF gt_zsce_shortage_gt IS INITIAL. MESSAGE 'No
    data found'(022) TYPE 'S' DISPLAY LIKE 'E'. CLEAR:gv_flg. gv_flg =
    'X'. EXIT. ENDIF. ENDIF."ADDED BY P10068208 CD 8053208 TR RD2K9A3BNU
    "ADDED BY Rahul Lal CD 8053208 TR RD2K9A3BNU

-    IF p_rsr_o = abap_true OR p_rsr_i = abap_true.

-      DELETE gt_zsce_shortage_gt  WHERE chrg_code EQ 'YUNB'.

-      DELETE gt_zsce_shortage_gt  WHERE chrg_code EQ 'YGAS'.

-      DELETE gt_zsce_shortage_gt  WHERE chrg_code EQ 'YRAR'.

-      IF gt_zsce_shortage_gt IS INITIAL.

-        MESSAGE 'No data found'(022) TYPE 'S' DISPLAY LIKE 'E'.

-        CLEAR:gv_flg. gv_flg = 'X'.

-        EXIT.

-      ENDIF.

-    ENDIF.
        "ADDED BY Rahul Lal CD 8053208 TR  RD2K9A3BNU
        SORT gt_zsce_shortage_gt BY lifnr zzserv_plant.

    ENDIF.

    "@ fetch accounting no. if invoice already generated REFRESH
    lt_shortage . lt_shortage = gt_zsce_shortage_gt. SORT lt_shortage BY
    invoice1. DELETE lt_shortage WHERE invoice1 IS INITIAL. DELETE
    ADJACENT DUPLICATES FROM lt_shortage COMPARING invoice1. LOOP AT
    lt_shortage INTO lw_shortage. APPEND lw_shortage-invoice1 TO
    lt_xblnr. CLEAR lw_shortage. ENDLOOP. REFRESH lt_shortage.

    IF lt_xblnr IS NOT INITIAL. SELECT bukrs belnr gjahr xblnr FROM bkpf
    CLIENT SPECIFIED INTO TABLE lt_bkpf FOR ALL ENTRIES IN lt_xblnr
    WHERE mandt = sy-mandt AND xblnr = lt_xblnr-table_line AND blart =
    'RV'. "'AV'. IF sy-subrc EQ 0. SORT lt_bkpf BY xblnr. ENDIF. ENDIF.
    REFRESH lt_xblnr.

    "@ Fetch incoterm

-   CLEAR:gt_tknum,gt_data,gt_tknum_scr.

-   LOOP AT gt_zsce_shortage_gt INTO gw_zsce_shortage_gt.

-    gw_tknum = gw_zsce_shortage_gt-tknum.

-    APPEND gw_tknum TO  gt_tknum.

-   

-    gw_tknum_scr-tknum = gw_zsce_shortage_gt-tknum.

-    gw_tknum_scr-scrtype = gw_zsce_shortage_gt-scrtype.

-    APPEND gw_tknum_scr TO  gt_tknum_scr.

-    CLEAR:gw_tknum,gw_zsce_shortage_gt,gw_tknum_scr.

-   ENDLOOP.

-   IF gt_tknum IS NOT INITIAL.

-    lcl_road_sr=>get_crosserver_data( ).

-   ENDIF.

```{=html}
<!-- -->
```
    REFRESH lt_shortage.

-   lt_shortage = gt_zsce_shortage_gt.

-   SORT lt_shortage BY bill_doc_no.

-   DELETE lt_shortage WHERE bill_doc_no IS INITIAL.

-   DELETE ADJACENT DUPLICATES FROM lt_shortage COMPARING bill_doc_no.

-   IF lt_shortage IS NOT INITIAL.

-    SELECT vbeln inco1

-      FROM vbrk CLIENT SPECIFIED

-      INTO TABLE lt_vbrk

-      FOR ALL ENTRIES IN lt_shortage

-      WHERE mandt = sy-mandt

-      AND   vbeln = lt_shortage-bill_doc_no.

-    IF sy-subrc EQ 0.

-      SORT lt_vbrk BY vbeln.

-    ENDIF.

-   ENDIF.

-   REFRESH lt_shortage.

```{=html}
<!-- -->
```
    "@ Consider only those shipment whose material group found
    IF s_mfgrp[] IS NOT INITIAL.
      CALL METHOD lcl_road_sr=>filter_qwik_shipment( ).
    ENDIF.

    IF gt_zsce_shortage_gt IS INITIAL.
      MESSAGE 'No data found for given query'(023) TYPE 'S' DISPLAY LIKE 'E'. "#EC NOTEXT

-    LEAVE TO SCREEN sy-dynnr.

-    RETURN.
        CLEAR:gv_flg. gv_flg = 'X'.
        EXIT.

    ENDIF.

    " Build unique reference no = vendor + service Plant +
    date(month)+ScrollType SORT gt_zsce_shortage_gt BY lifnr tknum.
    REFRESH lt_ref.

    LOOP AT gt_zsce_shortage_gt INTO lw_shortage. lw_shortage_t = lw_shortage. AT END OF tknum. "#EC
    AT_LOOP_WH IF lw_shortage_t-zzserv_plant IS INITIAL. CONCATENATE:
    'Service plant not found for vendor:'(024) lw_shortage_t-lifnr"#EC
    NOTEXT INTO lw_ref-remarks SEPARATED BY space. lw_ref-indicator =
    abap_true. ENDIF.

          CALL FUNCTION 'CONVERSION_EXIT_ALPHA_OUTPUT'
            EXPORTING
              input  = lw_shortage_t-lifnr
            IMPORTING
              output = lw_shortage_t-lifnr.

          IF  p_petc = abap_true.

            IF p_rsr_o = abap_true.
              CONCATENATE: lw_shortage_t-lifnr '-' gc_ptc '-'  lw_shortage_t-zzserv_plant
                           '-' lw_shortage_t-ro_outdate+4(2) '-' lw_shortage_t-ro_outdate+0(4) lc_o
                           INTO lw_ref-unq_ref_no.

            ELSEIF p_rsr_i = abap_true.

              CONCATENATE: lw_shortage_t-lifnr '-' gc_ptc '-'  lw_shortage_t-zzserv_plant
                        '-' lw_shortage_t-ro_outdate+4(2) '-' lw_shortage_t-ro_outdate+0(4) lc_i
                        INTO lw_ref-unq_ref_no.

    \*\* BOC added by Rahul Lal CD CD 8053208 ELSEIF p_ubil = abap_true.
    CONCATENATE: lw_shortage_t-lifnr '-' gc_ptc '-'
    lw_shortage_t-zzserv_plant '-' lw_shortage_t-ro_outdate+4(2) '-'
    lw_shortage_t-ro_outdate+0(4) lc_u INTO lw_ref-unq_ref_no. \*\* EOC
    added by Rahul Lal CD CD 8053208 ELSEIF p_cgr = abap_true.
    CONCATENATE: lw_shortage_t-lifnr '-' gc_ptc '-'
    lw_shortage_t-zzserv_plant '-' lw_shortage_t-ro_outdate+4(2) '-'
    lw_shortage_t-ro_outdate+0(4) lc_g INTO lw_ref-unq_ref_no.

            ELSEIF p_jio = abap_true.
              CONCATENATE: lw_shortage_t-lifnr '-' gc_ptc '-'  lw_shortage_t-zzserv_plant
                       '-' lw_shortage_t-ro_outdate+4(2) '-' lw_shortage_t-ro_outdate+0(4) lc_j
                       INTO lw_ref-unq_ref_no.
            ENDIF.

          ELSEIF p_rnm = abap_true.

            CONCATENATE: lw_shortage_t-lifnr '-' gc_rnm '-'  lw_shortage_t-zzserv_plant
                       '-' lw_shortage_t-ro_outdate+4(2) '-' lw_shortage_t-ro_outdate+0(4)
                       INTO lw_ref-unq_ref_no.
          ENDIF.
          CLEAR : lt_ref_ip,lt_ref_op.
          APPEND lw_ref TO lt_ref_ip.

          CALL FUNCTION 'Z_SCM_REF_CHECK'
            EXPORTING
              it_ref = lt_ref_ip
            IMPORTING
              et_ref = lt_ref_op.
          READ TABLE lt_ref_op INTO lw_ref_op INDEX 1.
          IF sy-subrc = 0.
            lw_ref-unq_ref_no = lw_ref_op-unq_ref_no.
          ENDIF.
          lw_ref-tknum = lw_shortage_t-tknum.
          APPEND lw_ref TO lt_ref.
          CLEAR lw_ref.
        ENDAT.
        CLEAR lw_shortage_t.

    ENDLOOP.

    SORT lt_ref BY tknum indicator. SORT gt_data BY tknum.

    IF lt_ref IS NOT INITIAL. LOOP AT gt_zsce_shortage_gt INTO
    lw_shortage_t . MOVE-CORRESPONDING lw_shortage_t TO lw_final. READ
    TABLE lt_ref INTO lw_ref WITH KEY tknum = lw_shortage_t-tknum
    indicator = abap_false BINARY SEARCH. IF sy-subrc EQ 0.
    lw_final-unique_ref_no = lw_ref-unq_ref_no. ENDIF.

          READ TABLE lt_bkpf INTO lw_bkpf WITH KEY xblnr = lw_shortage_t-invoice1 BINARY SEARCH.
          IF sy-subrc EQ 0.
            lw_final-account_doc1 = lw_bkpf-belnr.
          ENDIF.

-      READ TABLE gt_data INTO gw_data WITH KEY tknum = lw_shortage_t-tknum BINARY SEARCH.
          READ TABLE lt_vbrk INTO lw_vbrk WITH KEY vbeln = lw_shortage_t-bill_doc_no BINARY SEARCH.
          IF sy-subrc EQ 0.
            lw_final-incoterm = lw_vbrk-inco1.

-        lw_final-bukrs = gw_data-bukrs.
          ENDIF.

          lw_final-status = abap_true.
          APPEND lw_final TO gt_final.
          CLEAR lw_final.
        ENDLOOP.

    ELSE. LOOP AT gt_zsce_shortage_gt INTO lw_shortage_t .
    MOVE-CORRESPONDING lw_shortage_t TO lw_final.

          READ TABLE lt_bkpf INTO lw_bkpf WITH KEY xblnr = lw_shortage_t-invoice1 BINARY SEARCH.
          IF sy-subrc EQ 0.
            lw_final-account_doc1 = lw_bkpf-belnr.
          ENDIF.

          READ TABLE lt_vbrk INTO lw_vbrk WITH KEY vbeln = lw_shortage_t-bill_doc_no BINARY SEARCH.
          IF sy-subrc EQ 0.
            lw_final-incoterm = lw_vbrk-inco1.
          ENDIF.

-      READ TABLE gt_data INTO gw_data WITH KEY tknum = lw_shortage_t-tknum BINARY SEARCH.

-      IF sy-subrc EQ 0.

-        lw_final-incoterm = gw_data-inco1.

-        lw_final-bukrs = gw_data-bukrs.

-      ENDIF.

          APPEND lw_final TO gt_final.
          CLEAR :lw_final,gw_data.
        ENDLOOP.

    ENDIF.

    SORT gt_final BY lifnr. IF gt_final IS NOT INITIAL.

        SELECT lifnr name1 FROM lfa1
            INTO TABLE lt_lfa1 FOR
           ALL ENTRIES IN  gt_final
           WHERE lifnr = gt_final-lifnr.
        IF sy-subrc = 0.
          SORT lt_lfa1 BY lifnr.
        ENDIF.

        SORT gt_final BY status.
        CLEAR:gt_final_temp.
        gt_final_temp = gt_final.
        SORT gt_final_temp BY chrg_code.
        DELETE gt_final_temp WHERE chrg_code IS INITIAL.
        DELETE ADJACENT DUPLICATES FROM gt_final_temp COMPARING chrg_code.

        IF  gt_final_temp  IS NOT INITIAL.

          SELECT spras
                 kvewe
                 kappl
                 kschl
                 vtext
                 FROM t685t
                 INTO TABLE gt_t685t
                 FOR ALL ENTRIES IN gt_final_temp
                 WHERE  spras = sy-langu
                 AND  kvewe = 'A'
                 AND  kappl = 'F'
                 AND  kschl = gt_final_temp-chrg_code.
          IF sy-subrc = 0.
            SORT  gt_t685t BY  kschl.
          ENDIF.

          SELECT  name
                  numb
                  kschl
                  remarks
                  FROM zlog_stlmntvr
                  INTO TABLE gt_cond_desc
                  WHERE name = 'ZSCE_LD_CONDITIONS_DESC'
                  AND   active = abap_true.
          IF sy-subrc = 0.
            SORT gt_cond_desc BY kschl.
          ENDIF.

        ENDIF.

        LOOP AT gt_final ASSIGNING <lfs_final>.
          READ TABLE lt_lfa1 INTO lw_lfa1 WITH KEY lifnr = <lfs_final>-lifnr BINARY SEARCH.
          IF sy-subrc = 0.
            <lfs_final>-name1 = lw_lfa1-name1.
          ENDIF.

          READ TABLE gt_t685t INTO gw_t685t WITH KEY kschl = <lfs_final>-chrg_code BINARY SEARCH.
          IF sy-subrc NE 0.
            READ TABLE gt_cond_desc INTO gw_cond_desc WITH KEY kschl = <lfs_final>-chrg_code BINARY SEARCH.
            IF sy-subrc = 0.
              <lfs_final>-vtext = gw_cond_desc-remarks.
            ENDIF.
          ELSE.
            <lfs_final>-vtext = gw_t685t-vtext.
          ENDIF.

-      ELSE

-      ELSEIF <lfs_final>-chrg_code = 'YGAS'.

-        <lfs_final>-vtext = 'Gas Shrtg Recovery'(078).

    \*\*\* added by Rahul Lal CD CD 8053208

-      ELSEIF <lfs_final>-chrg_code = 'YRAR'.

-        <lfs_final>-vtext = 'RARFS Recovery'(082).

-      ELSEIF <lfs_final>-chrg_code = 'YUNB'.

-        <lfs_final>-vtext = 'Unbill Shrtg Recovery'(083).

    \*\* added by Rahul Lal CD CD 8053208

-      ENDIF.
          CLEAR:lw_final.
        ENDLOOP.

    ENDIF.

    "@ Update unique ref no. LOOP AT gt_final INTO lw_final WHERE status
    = abap_true. IF lw_final-unique_ref_no IS NOT INITIAL. UPDATE
    zsce_shortage_gt SET unique_ref_no = lw_final-unique_ref_no WHERE
    lifnr = lw_final-lifnr AND tknum = lw_final-tknum AND vbeln =
    lw_final-vbeln AND bill_doc_no = lw_final-bill_doc_no AND chrg_code
    = lw_final-chrg_code. IF sy-subrc EQ 0. lw_flag = abap_true. ENDIF.
    ENDIF. ENDLOOP.

    IF lw_flag = abap_true. COMMIT WORK. CLEAR lw_flag. ENDIF.

    IF gt_final\[\] IS INITIAL. MESSAGE 'No data found'(022) TYPE 'S'
    DISPLAY LIKE 'E'. "#EC NOTEXT CLEAR:gv_flg. gv_flg = 'X'. EXIT.
    ENDIF.

    ENDMETHOD. "road_sr_get_jio_data METHOD get_crosserver_data.

    TYPES:BEGIN OF lty_exec_var, name TYPE rvari_vnam, numb TYPE
    tvarv_numb, shtyp TYPE shtyp, shtype TYPE oig_tdstyp, mfrgr TYPE
    mfrgr, active TYPE zactive_flag, END OF lty_exec_var.

    DATA: lw_dest TYPE char70, lt_exec_var TYPE TABLE OF lty_exec_var,
    lw_exec_var TYPE lty_exec_var, lt_zsce_shortage_gt TYPE STANDARD
    TABLE OF zsce_shortage_gt, lw_zsce_shortage_gt TYPE
    zsce_shortage_gt.

    CONSTANTS:lc_name TYPE rvari_vnam VALUE
    'ZSCM_QWIK_CROSSSERVEER_LD_RFC', lc_ld_dash_comm_mfrgr_seper TYPE
    rvari_vnam VALUE 'ZSCM_LD_DASH_COMM_MFRGR_SEPER'.

    SELECT name numb shtyp shtype mfrgr active FROM zlog_exec_var CLIENT
    SPECIFIED INTO TABLE lt_exec_var WHERE mandt = sy-mandt AND name =
    lc_ld_dash_comm_mfrgr_seper AND active = abap_true. IF sy-subrc = 0.
    SORT lt_exec_var BY name. ENDIF.

    SELECT SINGLE remarks FROM zlog_stlmntvr CLIENT SPECIFIED INTO
    lw_dest WHERE mandt = sy-mandt AND name = lc_name AND kschl = 'H'
    AND active = abap_true. IF sy-subrc \<\> 0. CLEAR lw_dest. ENDIF.

    IF gt_tknum IS NOT INITIAL AND lw_dest IS NOT INITIAL.

        CLEAR:gw_flgact.
        SELECT SINGLE active
              FROM zlog_exec_var CLIENT SPECIFIED
              INTO lw_act
              WHERE mandt = sy-mandt
              AND name = lc_ld_data
              AND active = abap_true.
        IF sy-subrc = 0.
          gw_flgact = abap_true.
        ENDIF.

        IF gw_flgact = abap_true.
          IF p_petc = abap_true.
            lv_flag = abap_true.
          ELSE.
            CLEAR lv_flag.
          ENDIF.
          CALL FUNCTION 'Z_SCE_QWIK_LD_DATA_RP2' DESTINATION lw_dest
            EXPORTING
              it_tknum     = gt_tknum
              it_xblnr     = gt_xblnr
              it_tknum_scr = gt_tknum_scr
              i_flag       = lv_flag
            IMPORTING
              et_ld_data   = gt_data
              et_bkpf      = gt_bkpf.
        ELSE.
          CALL FUNCTION 'Z_SCE_QWIK_CROSSSERVER_LD_DATA' DESTINATION lw_dest
            EXPORTING
              it_tknum     = gt_tknum
              it_xblnr     = gt_xblnr
              it_tknum_scr = gt_tknum_scr
            IMPORTING
              et_ld_data   = gt_data
              et_bkpf      = gt_bkpf.
        ENDIF.

        IF p_petc = abap_true.

          CLEAR:lt_zsce_shortage_gt.
          lt_zsce_shortage_gt = gt_zsce_shortage_gt.

          SORT  gt_data BY tknum vbeln bill_doc_no.
          LOOP AT  lt_zsce_shortage_gt INTO  lw_zsce_shortage_gt.

            READ TABLE gt_data INTO gw_data WITH KEY tknum = lw_zsce_shortage_gt-tknum
                                                     vbeln = lw_zsce_shortage_gt-vbeln
                                                     bill_doc_no = lw_zsce_shortage_gt-bill_doc_no
                                                     BINARY SEARCH.
            IF sy-subrc = 0.
              READ TABLE lt_exec_var INTO lw_exec_var WITH KEY shtype =  gw_data-shtyp
                                                               mfrgr  =  lw_zsce_shortage_gt-mfrgr.
              IF sy-subrc = 0.
                DELETE gt_zsce_shortage_gt WHERE  tknum = lw_zsce_shortage_gt-tknum
                                           AND    vbeln = lw_zsce_shortage_gt-vbeln
                                           AND    bill_doc_no = lw_zsce_shortage_gt-bill_doc_no.
              ENDIF.
            ENDIF.
          ENDLOOP.
        ENDIF.

    ENDIF. ENDMETHOD. "get_crosserver_data METHOD road_sr_get_qwik_data.

    TYPES: BEGIN OF lty_ref, tknum TYPE tknum, unq_ref_no TYPE
    zunq_ref_no, remarks TYPE z1remark, indicator TYPE char1, END OF
    lty_ref,

             BEGIN OF lty_bkpf,
             bukrs TYPE bukrs,
             belnr TYPE belnr_d,
             gjahr TYPE gjahr,
             xblnr TYPE xblnr1,
             END OF lty_bkpf,

             BEGIN OF lty_vbrk,
             vbeln TYPE vbeln_vf,
             inco1 TYPE inco1,
             END OF lty_vbrk,

             BEGIN OF lty_kna1,
             kunnr TYPE kunnr,
             name1 TYPE name1_gp,
             END OF   lty_kna1,

             BEGIN OF lty_lfa1,
             lifnr  TYPE lifnr,
             name1 TYPE name1_gp,
             END OF   lty_lfa1.

    DATA: lt_xblnr TYPE TABLE OF xblnr1, lt_shortage TYPE TABLE OF
    zsce_shortage_gt, lt_ref TYPE TABLE OF lty_ref, lt_bkpf TYPE TABLE
    OF lty_bkpf, lt_vbrk TYPE TABLE OF lty_vbrk, lw_shortage TYPE
    zsce_shortage_gt,

-        lv_net_val    TYPE          netwr_fp,
            lw_vbrk       TYPE          lty_vbrk,
            lw_shortage_t TYPE          zsce_shortage_gt,

-        lv_tabix      TYPE          sy-tabix,
            lw_bkpf       TYPE          lty_bkpf,
            lw_ref        TYPE          lty_ref,
            lw_final      TYPE          lty_final,
            lw_flag       TYPE          char1,
            lt_kna1     TYPE TABLE OF lty_kna1,
            lw_kna1     TYPE TABLE OF lty_kna1,
            lt_lfa1     TYPE TABLE OF lty_lfa1,
            lw_lfa1     TYPE          lty_lfa1,
            lt_business  TYPE RANGE OF zsce_business,
            lw_business  LIKE LINE OF lt_business,
            lt_chrg_code TYPE RANGE OF kschl,
            lw_chrg_code LIKE LINE  OF lt_chrg_code.

    FIELD-SYMBOLS:`<lfs_transp>`{=html} LIKE LINE OF s_transp.

-               <lfs_shortage> TYPE zsce_shortage_gt.

    "--\>Added by Rohit Srivastava 0n 24-04-2020. CONSTANTS:lc_i TYPE
    char2 VALUE '-I', lc_o TYPE char2 VALUE '-O', lc_u TYPE char2 VALUE
    '-U', lc_g TYPE char2 VALUE '-G', lc_j TYPE char2 VALUE '-J', lc_i1
    TYPE c VALUE 'I', lc_eq TYPE char2 VALUE 'EQ'."--\>End of Changes

    DATA: lt_ref_ip TYPE TABLE OF lty_ref, lw_ref_ip TYPE lty_ref,
    lt_ref_op TYPE TABLE OF lty_ref, lw_ref_op TYPE lty_ref.

    REFRESH gt_final.

    IF s_date\[\] IS INITIAL. MESSAGE 'Date should not be initial'(021)
    TYPE 'S' DISPLAY LIKE 'E'. "#EC NOTEXT CLEAR:gv_flg. gv_flg = 'X'.
    EXIT.

-    LEAVE TO SCREEN sy-dynnr.

-     LEAVE TO SCREEN 0.

-    RETURN.

    ENDIF.

    LOOP AT s_transp ASSIGNING `<lfs_transp>`{=html}. CALL FUNCTION
    'CONVERSION_EXIT_ALPHA_INPUT' EXPORTING input =
    `<lfs_transp>`{=html}-low IMPORTING output =
    `<lfs_transp>`{=html}-low. ENDLOOP.

    lw_business-sign = 'I'. lw_business-option = 'EQ'. lw_business-low =
    'RJIL'. APPEND lw_business TO lt_business. CLEAR : lw_business-low.
    lw_business-low = 'JIO'. APPEND lw_business TO lt_business. CLEAR :
    lw_business. *Select * required to fetch all details IF p_petc =
    abap_true. IF p_rsr_o = 'X'. " Outbound SELECT \* FROM
    zsce_shortage_gt INTO TABLE gt_zsce_shortage_gt WHERE lifnr IN
    s_transp\[\] AND ro_outdate IN s_date\[\] AND scrtype IN ('OBRO','
    '). ELSEIF p_rsr_i = abap_true. "Inbound SELECT \* FROM
    zsce_shortage_gt INTO TABLE gt_zsce_shortage_gt WHERE lifnr IN
    s_transp\[\] AND ro_outdate IN s_date\[\] AND scrtype = 'INRO'.
    ELSE. \*\* commented by Rahul Lal CD CD 8053208

-      SELECT SINGLE active

-      FROM zlog_stlmntvr CLIENT SPECIFIED

-      INTO lw_active

-      WHERE mandt = sy-mandt

-      AND name = 'ZSCM_LD_GAS_ACTIVE'

-      AND active = abap_true.

-      IF sy-subrc = 0.

    \*\* commented by Rahul Lal CD CD 8053208 SELECT \* FROM
    zsce_shortage_gt INTO TABLE gt_zsce_shortage_gt WHERE lifnr IN
    s_transp\[\] AND ro_outdate IN s_date\[\]. \*\* commented by Rahul
    Lal CD CD 8053208

-      ELSE.

-        MESSAGE 'LD Dashboard for Gas is not active'(079) TYPE 'S' DISPLAY LIKE 'E'. "#EC NOTEXT

-        CLEAR:gv_flg. gv_flg = 'X'.

-        EXIT.

-      ENDIF.

    \*\* commented by Rahul Lal CD CD 8053208 ENDIF. ELSE. SELECT \*
    FROM zsce_shortage_gt INTO TABLE gt_zsce_shortage_gt WHERE lifnr IN
    s_transp\[\] AND ro_outdate IN s_date\[\]. ENDIF.

    IF sy-subrc NE 0. MESSAGE 'No data found'(022) TYPE 'S' DISPLAY LIKE
    'E'. "#EC NOTEXT

-    LEAVE TO SCREEN sy-dynnr.

-    RETURN.
        CLEAR:gv_flg. gv_flg = 'X'.
        EXIT.

    ELSE.

        DELETE gt_zsce_shortage_gt WHERE business IN lt_business.

        IF p_cgr = abap_true.
          lw_chrg_code-sign   = 'I'.
          lw_chrg_code-option = 'EQ'.
          lw_chrg_code-low    = 'YGAS'.
          APPEND lw_chrg_code TO lt_chrg_code.
          CLEAR  : lw_chrg_code-low.
          lw_chrg_code-low    = 'YRAR'.
          APPEND lw_chrg_code TO lt_chrg_code.
          CLEAR  : lw_chrg_code.

          DELETE gt_zsce_shortage_gt  WHERE chrg_code NOT IN lt_chrg_code.
          IF gt_zsce_shortage_gt IS INITIAL.
            MESSAGE 'No data found'(022) TYPE 'S' DISPLAY LIKE 'E'.
            CLEAR:gv_flg. gv_flg = 'X'.
            EXIT.
          ENDIF.
        ENDIF.
        "ADDED BY P10068208 CD 8053208 TR  RD2K9A3BNU
        IF p_ubil = abap_true.
          DELETE gt_zsce_shortage_gt  WHERE chrg_code NE 'YUNB'.
          IF gt_zsce_shortage_gt IS INITIAL.
            MESSAGE 'No data found'(022) TYPE 'S' DISPLAY LIKE 'E'.
            CLEAR:gv_flg. gv_flg = 'X'.
            EXIT.
          ENDIF.
        ENDIF.
        "ADDED BY P10068208 CD 8053208 TR  RD2K9A3BNU
        IF p_rsr_o = abap_true OR p_rsr_i = abap_true.
          DELETE gt_zsce_shortage_gt  WHERE chrg_code EQ 'YUNB'.
          DELETE gt_zsce_shortage_gt  WHERE chrg_code EQ 'YGAS'.
          DELETE gt_zsce_shortage_gt  WHERE chrg_code EQ 'YRAR'.
          DELETE gt_zsce_shortage_gt  WHERE chrg_code EQ 'YJIN'.
          DELETE gt_zsce_shortage_gt  WHERE chrg_code EQ 'YJUB'.
          DELETE gt_zsce_shortage_gt  WHERE chrg_code EQ 'YCRM'.

          IF gt_zsce_shortage_gt IS INITIAL.
            MESSAGE 'No data found'(022) TYPE 'S' DISPLAY LIKE 'E'.
            CLEAR:gv_flg. gv_flg = 'X'.
            EXIT.
          ENDIF.
        ENDIF.
        "ADDED BY Rahul Lal CD 8053208 TR  RD2K9A3BNU
        SORT gt_zsce_shortage_gt BY lifnr zzserv_plant.

    ENDIF.

    "@ fetch accounting no. if invoice already generated REFRESH
    lt_shortage . lt_shortage = gt_zsce_shortage_gt. SORT lt_shortage BY
    invoice1. DELETE lt_shortage WHERE invoice1 IS INITIAL. DELETE
    ADJACENT DUPLICATES FROM lt_shortage COMPARING invoice1. LOOP AT
    lt_shortage INTO lw_shortage. APPEND lw_shortage-invoice1 TO
    lt_xblnr. CLEAR lw_shortage. ENDLOOP. REFRESH lt_shortage.

    IF lt_xblnr IS NOT INITIAL. SELECT bukrs belnr gjahr xblnr FROM bkpf
    CLIENT SPECIFIED INTO TABLE lt_bkpf FOR ALL ENTRIES IN lt_xblnr
    WHERE mandt = sy-mandt AND xblnr = lt_xblnr-table_line AND blart =
    'RV'. "'AV'. IF sy-subrc EQ 0. SORT lt_bkpf BY xblnr. ENDIF. ENDIF.
    REFRESH lt_xblnr.

    "@ Fetch incoterm CLEAR:gt_tknum,gt_data,gt_tknum_scr. LOOP AT
    gt_zsce_shortage_gt INTO gw_zsce_shortage_gt. gw_tknum =
    gw_zsce_shortage_gt-tknum. APPEND gw_tknum TO gt_tknum.

        gw_tknum_scr-tknum = gw_zsce_shortage_gt-tknum.
        gw_tknum_scr-scrtype = gw_zsce_shortage_gt-scrtype.
        APPEND gw_tknum_scr TO  gt_tknum_scr.
        CLEAR:gw_tknum,gw_zsce_shortage_gt,gw_tknum_scr.

    ENDLOOP.

    IF gt_tknum IS NOT INITIAL. lcl_road_sr=\>get_crosserver_data( ).
    ENDIF.

    REFRESH lt_shortage.

-   lt_shortage = gt_zsce_shortage_gt.

-   SORT lt_shortage BY bill_doc_no.

-   DELETE lt_shortage WHERE bill_doc_no IS INITIAL.

-   DELETE ADJACENT DUPLICATES FROM lt_shortage COMPARING bill_doc_no.

-   IF lt_shortage IS NOT INITIAL.

-    SELECT vbeln inco1

-      FROM vbrk CLIENT SPECIFIED

-      INTO TABLE lt_vbrk

-      FOR ALL ENTRIES IN lt_shortage

-      WHERE mandt = sy-mandt

-      AND   vbeln = lt_shortage-bill_doc_no.

-    IF sy-subrc EQ 0.

-      SORT lt_vbrk BY vbeln.

-    ENDIF.

-   ENDIF.

-   REFRESH lt_shortage.

```{=html}
<!-- -->
```
    "@ Consider only those shipment whose material group found
    IF s_mfgrp[] IS NOT INITIAL.
      CALL METHOD lcl_road_sr=>filter_qwik_shipment( ).
    ENDIF.

    IF gt_zsce_shortage_gt IS INITIAL.
      MESSAGE 'No data found for given query'(023) TYPE 'S' DISPLAY LIKE 'E'. "#EC NOTEXT

-    LEAVE TO SCREEN sy-dynnr.

-    RETURN.
        CLEAR:gv_flg. gv_flg = 'X'.
        EXIT.

    ENDIF.

    " Build unique reference no = vendor + service Plant +
    date(month)+ScrollType SORT gt_zsce_shortage_gt BY lifnr tknum.
    REFRESH lt_ref.

    LOOP AT gt_zsce_shortage_gt INTO lw_shortage. lw_shortage_t = lw_shortage. AT END OF tknum. "#EC
    AT_LOOP_WH IF lw_shortage_t-zzserv_plant IS INITIAL. CONCATENATE:
    'Service plant not found for vendor:'(024) lw_shortage_t-lifnr"#EC
    NOTEXT INTO lw_ref-remarks SEPARATED BY space. lw_ref-indicator =
    abap_true. ENDIF.

          CALL FUNCTION 'CONVERSION_EXIT_ALPHA_OUTPUT'
            EXPORTING
              input  = lw_shortage_t-lifnr
            IMPORTING
              output = lw_shortage_t-lifnr.

          IF  p_petc = abap_true.

            IF p_rsr_o = abap_true.
              CONCATENATE: lw_shortage_t-lifnr '-' gc_ptc '-'  lw_shortage_t-zzserv_plant
                           '-' lw_shortage_t-ro_outdate+4(2) '-' lw_shortage_t-ro_outdate+0(4) lc_o
                           INTO lw_ref-unq_ref_no.

            ELSEIF p_rsr_i = abap_true.

              CONCATENATE: lw_shortage_t-lifnr '-' gc_ptc '-'  lw_shortage_t-zzserv_plant
                        '-' lw_shortage_t-ro_outdate+4(2) '-' lw_shortage_t-ro_outdate+0(4) lc_i
                        INTO lw_ref-unq_ref_no.

    \*\* BOC added by Rahul Lal CD CD 8053208 ELSEIF p_ubil = abap_true.
    CONCATENATE: lw_shortage_t-lifnr '-' gc_ptc '-'
    lw_shortage_t-zzserv_plant '-' lw_shortage_t-ro_outdate+4(2) '-'
    lw_shortage_t-ro_outdate+0(4) lc_u INTO lw_ref-unq_ref_no. \*\* EOC
    added by Rahul Lal CD CD 8053208 ELSEIF p_cgr = abap_true.
    CONCATENATE: lw_shortage_t-lifnr '-' gc_ptc '-'
    lw_shortage_t-zzserv_plant '-' lw_shortage_t-ro_outdate+4(2) '-'
    lw_shortage_t-ro_outdate+0(4) lc_g INTO lw_ref-unq_ref_no.

            ELSEIF p_jio = abap_true.
              CONCATENATE: lw_shortage_t-lifnr '-' gc_ptc '-'  lw_shortage_t-zzserv_plant
                       '-' lw_shortage_t-ro_outdate+4(2) '-' lw_shortage_t-ro_outdate+0(4) lc_j
                       INTO lw_ref-unq_ref_no.
            ENDIF.

          ELSEIF p_rnm = abap_true.

            CONCATENATE: lw_shortage_t-lifnr '-' gc_rnm '-'  lw_shortage_t-zzserv_plant
                       '-' lw_shortage_t-erdat+4(2) '-' lw_shortage_t-erdat+0(4)
                       INTO lw_ref-unq_ref_no.
          ENDIF.

          CLEAR : lt_ref_ip,lt_ref_op.
          APPEND lw_ref TO lt_ref_ip.

          CALL FUNCTION 'Z_SCM_REF_CHECK'
            EXPORTING
              it_ref = lt_ref_ip
            IMPORTING
              et_ref = lt_ref_op.
          READ TABLE lt_ref_op INTO lw_ref_op INDEX 1.
          IF sy-subrc = 0.
            lw_ref-unq_ref_no = lw_ref_op-unq_ref_no.
          ENDIF.
          lw_ref-tknum = lw_shortage_t-tknum.
          APPEND lw_ref TO lt_ref.
          CLEAR lw_ref.
        ENDAT.
        CLEAR lw_shortage_t.

    ENDLOOP.

    SORT lt_ref BY tknum indicator. SORT gt_data BY tknum.

    IF lt_ref IS NOT INITIAL. LOOP AT gt_zsce_shortage_gt INTO
    lw_shortage_t . MOVE-CORRESPONDING lw_shortage_t TO lw_final. READ
    TABLE lt_ref INTO lw_ref WITH KEY tknum = lw_shortage_t-tknum
    indicator = abap_false BINARY SEARCH. IF sy-subrc EQ 0.
    lw_final-unique_ref_no = lw_ref-unq_ref_no. ENDIF.

          READ TABLE lt_bkpf INTO lw_bkpf WITH KEY xblnr = lw_shortage_t-invoice1 BINARY SEARCH.
          IF sy-subrc EQ 0.
            lw_final-account_doc1 = lw_bkpf-belnr.
          ENDIF.

          READ TABLE gt_data INTO gw_data WITH KEY tknum = lw_shortage_t-tknum BINARY SEARCH.
          IF sy-subrc EQ 0.
            lw_final-incoterm = gw_data-inco1.
            lw_final-bukrs = gw_data-bukrs.
          ENDIF.

          lw_final-status = abap_true.
          APPEND lw_final TO gt_final.
          CLEAR lw_final.
        ENDLOOP.

    ELSE. LOOP AT gt_zsce_shortage_gt INTO lw_shortage_t .
    MOVE-CORRESPONDING lw_shortage_t TO lw_final.

          READ TABLE lt_bkpf INTO lw_bkpf WITH KEY xblnr = lw_shortage_t-invoice1 BINARY SEARCH.
          IF sy-subrc EQ 0.
            lw_final-account_doc1 = lw_bkpf-belnr.
          ENDIF.

-      READ TABLE lt_vbrk INTO lw_vbrk WITH KEY vbeln = lw_shortage_t-bill_doc_no BINARY SEARCH.

-      IF sy-subrc EQ 0.

-        lw_final-incoterm = lw_vbrk-inco1.

-      ENDIF.
          READ TABLE gt_data INTO gw_data WITH KEY tknum = lw_shortage_t-tknum BINARY SEARCH.
          IF sy-subrc EQ 0.
            lw_final-incoterm = gw_data-inco1.
            lw_final-bukrs = gw_data-bukrs.
          ENDIF.

          APPEND lw_final TO gt_final.
          CLEAR :lw_final,gw_data.
        ENDLOOP.

    ENDIF.

    SORT gt_final BY lifnr. IF gt_final IS NOT INITIAL.

        SELECT lifnr name1 FROM lfa1
            INTO TABLE lt_lfa1 FOR
           ALL ENTRIES IN  gt_final
           WHERE lifnr = gt_final-lifnr.
        IF sy-subrc = 0.
          SORT lt_lfa1 BY lifnr.
        ENDIF.

        SORT gt_final BY status.
        CLEAR:gt_final_temp.
        gt_final_temp = gt_final.
        SORT gt_final_temp BY chrg_code.
        DELETE gt_final_temp WHERE chrg_code IS INITIAL.
        DELETE ADJACENT DUPLICATES FROM gt_final_temp COMPARING chrg_code.

        IF  gt_final_temp  IS NOT INITIAL.

          SELECT spras
                 kvewe
                 kappl
                 kschl
                 vtext
                 FROM t685t
                 INTO TABLE gt_t685t
                 FOR ALL ENTRIES IN gt_final_temp
                 WHERE  spras = sy-langu
                 AND  kvewe = 'A'
                 AND  kappl = 'F'
                 AND  kschl = gt_final_temp-chrg_code.
          IF sy-subrc = 0.
            SORT  gt_t685t BY  kschl.
          ENDIF.

          SELECT  name
                  numb
                  kschl
                  remarks
                  FROM zlog_stlmntvr
                  INTO TABLE gt_cond_desc
                  WHERE name = 'ZSCE_LD_CONDITIONS_DESC'
                  AND   active = abap_true.
          IF sy-subrc = 0.
            SORT gt_cond_desc BY kschl.
          ENDIF.

        ENDIF.

        LOOP AT gt_final ASSIGNING <lfs_final>.
          READ TABLE lt_lfa1 INTO lw_lfa1 WITH KEY lifnr = <lfs_final>-lifnr BINARY SEARCH.
          IF sy-subrc = 0.
            <lfs_final>-name1 = lw_lfa1-name1.
          ENDIF.

          READ TABLE gt_t685t INTO gw_t685t WITH KEY kschl = <lfs_final>-chrg_code BINARY SEARCH.
          IF sy-subrc NE 0.
            READ TABLE gt_cond_desc INTO gw_cond_desc WITH KEY kschl = <lfs_final>-chrg_code BINARY SEARCH.
            IF sy-subrc = 0.
              <lfs_final>-vtext = gw_cond_desc-remarks.
            ENDIF.
          ELSE.
            <lfs_final>-vtext = gw_t685t-vtext.
          ENDIF.

-      ELSE

-      ELSEIF <lfs_final>-chrg_code = 'YGAS'.

-        <lfs_final>-vtext = 'Gas Shrtg Recovery'(078).

    \*\*\* added by Rahul Lal CD CD 8053208

-      ELSEIF <lfs_final>-chrg_code = 'YRAR'.

-        <lfs_final>-vtext = 'RARFS Recovery'(082).

-      ELSEIF <lfs_final>-chrg_code = 'YUNB'.

-        <lfs_final>-vtext = 'Unbill Shrtg Recovery'(083).

    \*\* added by Rahul Lal CD CD 8053208

-      ENDIF.
          CLEAR:lw_final.
        ENDLOOP.

    ENDIF.

    "@ Update unique ref no. LOOP AT gt_final INTO lw_final WHERE status
    = abap_true. IF lw_final-unique_ref_no IS NOT INITIAL. UPDATE
    zsce_shortage_gt SET unique_ref_no = lw_final-unique_ref_no WHERE
    lifnr = lw_final-lifnr AND tknum = lw_final-tknum AND vbeln =
    lw_final-vbeln AND bill_doc_no = lw_final-bill_doc_no AND chrg_code
    = lw_final-chrg_code. IF sy-subrc EQ 0. lw_flag = abap_true. ENDIF.
    ENDIF. ENDLOOP.

    IF lw_flag = abap_true. COMMIT WORK. CLEAR lw_flag. ENDIF.

    IF gt_final\[\] IS INITIAL. MESSAGE 'No data found'(022) TYPE 'S'
    DISPLAY LIKE 'E'. "#EC NOTEXT CLEAR:gv_flg. gv_flg = 'X'. EXIT.
    ENDIF.

    ENDMETHOD. "road_sr_get_qwik_data METHOD create_obj. IF go_ref_alv
    IS BOUND. go_ref_alv-\>free( ). ENDIF.

    IF go_ref_dock IS BOUND. go_ref_dock-\>free( ). ENDIF.

    CREATE OBJECT go_ref_dock EXPORTING side =
    cl_gui_docking_container=\>dock_at_left extension = 1530 EXCEPTIONS
    cntl_error = 1 cntl_system_error = 2 create_error = 3 lifetime_error
    = 4 lifetime_dynpro_dynpro_link = 5 OTHERS = 6. IF sy-subrc \<\> 0.
    MESSAGE ID sy-msgid TYPE sy-msgty NUMBER sy-msgno WITH sy-msgv1
    sy-msgv2 sy-msgv3 sy-msgv4. ENDIF.

    CREATE OBJECT go_ref_doc.

    CREATE OBJECT go_ref_alv EXPORTING i_parent = go_ref_dock EXCEPTIONS
    error_cntl_create = 1 error_cntl_init = 2 error_cntl_link = 3
    error_dp_create = 4 OTHERS = 5. IF sy-subrc \<\> 0. MESSAGE ID
    sy-msgid TYPE sy-msgty NUMBER sy-msgno WITH sy-msgv1 sy-msgv2
    sy-msgv3 sy-msgv4. ENDIF.

    ENDMETHOD. "create_obj

    METHOD display_alv.

    DATA : lw_lvc_lay TYPE lvc_s\_layo. DATA : lt_sort TYPE STANDARD
    TABLE OF lvc_s\_sort, lw_sort TYPE lvc_s\_sort, lt_grp TYPE TABLE OF
    lvc_s\_sgrp, lw_grp TYPE lvc_s\_sgrp, lw_flg TYPE char1.

    DATA : lt_functions TYPE ui_functions. CLEAR: lw_sort.

    CLEAR lt_functions.

    IF p_fril EQ abap_true.

        READ TABLE gt_fcatlog ASSIGNING <gfs_fcat> WITH KEY fieldname = 'CUST_CREDIT_AMT'.
        IF sy-subrc EQ 0.
          <gfs_fcat>-do_sum = 'X'.
        ENDIF.

        lw_sort-fieldname = 'LIFNR'.
        lw_sort-up = 'X'.
        APPEND lw_sort TO lt_sort.
        CLEAR: lw_sort.



        lw_sort-fieldname = 'UNIQUE_REF_NO2'.
        lw_sort-up = 'X'.
        lw_sort-expa = 'X'.
        lw_sort-subtot = 'X'.
        APPEND lw_sort TO lt_sort.
        CLEAR: lw_sort.

    ELSEIF p_rcust EQ abap_true OR p_fcust EQ abap_true. READ TABLE
    gt_fcatlog ASSIGNING `<gfs_fcat>`{=html} WITH KEY fieldname =
    'CUST_CREDIT_AMT'. IF sy-subrc EQ 0. `<gfs_fcat>`{=html}-do_sum =
    'X'. ENDIF. \*\* ( by pwc_159 on 05.04.2018 , Functional: Yogendra .
    APPEND cl_gui_alv_grid=\>mc_fc_loc_append_row TO lt_functions.
    APPEND cl_gui_alv_grid=\>mc_fc_loc_cut TO lt_functions. APPEND
    cl_gui_alv_grid=\>mc_fc_loc_copy TO lt_functions. APPEND
    cl_gui_alv_grid=\>mc_fc_loc_copy_row TO lt_functions. APPEND
    cl_gui_alv_grid=\>mc_mb_export TO lt_functions. APPEND
    cl_gui_alv_grid=\>mc_fc_loc_insert_row TO lt_functions. APPEND
    cl_gui_alv_grid=\>mc_fc_loc_delete_row TO lt_functions. APPEND
    cl_gui_alv_grid=\>mc_fc_loc_undo TO lt_functions. APPEND
    cl_gui_alv_grid=\>mc_mb_paste TO lt_functions. \*\* by pwc_159 on
    05.04.2018 ).

    ELSEIF p_tfcp EQ abap_true. READ TABLE gt_fcatlog ASSIGNING
    `<gfs_fcat>`{=html} WITH KEY fieldname = 'RECOVERY_VAL'. IF sy-subrc
    EQ 0. `<gfs_fcat>`{=html}-do_sum = 'X'. ENDIF.

        lw_sort-fieldname = 'UNIQUE_REF_NO'."'LIFNR'.

        lw_sort-up = 'X'.
        lw_sort-subtot = 'X'.
        lw_sort-expa = 'X'.
        APPEND lw_sort TO lt_sort.
        CLEAR: lw_sort.

    ENDIF.

    lw_lvc_lay-zebra = 'X'. lw_lvc_lay-sel_mode = 'D'.

    CLEAR:lw_flg. IF p_crm = abap_true. lw_flg = abap_true. ENDIF.

    IF p_jinsu = abap_true. lw_flg = abap_true. ENDIF.

    IF lw_flg \<\> abap_true. SET HANDLER lcl_road_sr=\>toolbar FOR
    go_ref_alv. ENDIF.

    SET HANDLER lcl_road_sr=\>user_command FOR go_ref_alv. SET HANDLER
    lcl_road_sr=\>hotspot_click FOR go_ref_alv.

    "(BOC by eswara on 09.08.2019 12:20:08 DATA : lw_excludebutton TYPE
    ui_func, lt_excludebutton TYPE ui_functions.

    "excluding graph anf info button of alv toolbar lw_excludebutton =
    cl_gui_alv_grid=\>mc_fc_graph. APPEND lw_excludebutton TO
    lt_excludebutton. CLEAR lw_excludebutton.

    lw_excludebutton = cl_gui_alv_grid=\>mc_fc_info. APPEND
    lw_excludebutton TO lt_excludebutton. CLEAR lw_excludebutton.

    "(EOC by eswara on 09.08.2019 12:20:08

    CALL METHOD go_ref_alv-\>set_table_for_first_display EXPORTING
    is_layout = lw_lvc_lay it_toolbar_excluding = lt_excludebutton
    "lt_functions CHANGING it_outtab = gt_final" Output Table
    it_fieldcatalog = gt_fcatlog it_sort = lt_sort EXCEPTIONS
    invalid_parameter_combination = 1 program_error = 2 too_many_lines =
    3 OTHERS = 4. IF sy-subrc \<\> 0. MESSAGE ID sy-msgid TYPE sy-msgty
    NUMBER sy-msgno WITH sy-msgv1 sy-msgv2 sy-msgv3 sy-msgv4. ENDIF.

    ENDMETHOD. "display_alv METHOD toolbar. DATA: ls_toolbar TYPE
    stb_button.

    ls_toolbar-function = 'GEN'. "#EC NOTEXT ls_toolbar-icon =
    icon_generate.

    IF p_tfcp = abap_true OR p_fcust = abap_true. ls_toolbar-text = 'LD
    Credit Note'(025). "#EC NOTEXT ELSEIF p_fril = abap_true.
    ls_toolbar-text = 'LD Invoice on FCPL'(026)."#EC NOTEXT ELSE.
    ls_toolbar-text = 'Commercial Credit Note'(027). "#EC NOTEXT ENDIF.

    ls_toolbar-butn_type = '0'. APPEND ls_toolbar TO
    e_object-\>mt_toolbar. CLEAR : ls_toolbar.

    ls_toolbar-function = 'FI'. "#EC NOTEXT ls_toolbar-icon =
    icon_generate.

    IF p_tfcp = abap_true OR p_fril = abap_true. ls_toolbar-text = 'FI
    Entry'(028). "#EC NOTEXT ELSE. ls_toolbar-text = 'FI
    Generate'(029)."#EC NOTEXT ENDIF.

    IF p_rcust EQ abap_true. ls_toolbar-disabled = abap_true. ELSE.
    ls_toolbar-disabled = abap_false. ENDIF.

    ls_toolbar-butn_type = '0'. APPEND ls_toolbar TO
    e_object-\>mt_toolbar. CLEAR : ls_toolbar.

    ls_toolbar-function = 'CREDIT'. "#EC NOTEXT ls_toolbar-icon =
    icon_generate.

    IF p_fril = abap_true. ls_toolbar-text = 'LD Credit Note'(025). "#EC
    NOTEXT ELSE. ls_toolbar-text = 'Credit'(030)."#EC NOTEXT ENDIF.

    IF p_fril EQ abap_true OR p_rcust EQ abap_true. ls_toolbar-disabled
    = abap_false. ELSE. ls_toolbar-disabled = abap_true. ENDIF.

    ls_toolbar-butn_type = '0'. APPEND ls_toolbar TO
    e_object-\>mt_toolbar. CLEAR : ls_toolbar.

    IF p_tfcp EQ abap_true. DELETE e_object-\>mt_toolbar WHERE function
    = 'CREDIT'. ENDIF.

    IF p_rcust EQ abap_true OR p_fcust EQ abap_true. DELETE
    e_object-\>mt_toolbar WHERE function = 'CREDIT'. DELETE
    e_object-\>mt_toolbar WHERE function = 'FI'. ENDIF.

    IF p_fcust IS NOT INITIAL. ls_toolbar-function = 'DMS'. "#EC NOTEXT
    ls_toolbar-icon = icon_attachment. ls_toolbar-text = 'Attach
    Invoice'(031)."#EC NOTEXT ls_toolbar-butn_type = '0'. APPEND
    ls_toolbar TO e_object-\>mt_toolbar. CLEAR : ls_toolbar. ENDIF.

    ls_toolbar-icon = icon_cancel. IF p_tfcp = abap_true." OR p_fcust =
    abap_true. ls_toolbar-function = 'LCRV'. "#EC NOTEXT ls_toolbar-text
    = 'LD Credit Note Reversal'(032)."#EC NOTEXT ELSEIF p_fril =
    abap_true. ls_toolbar-function = 'LDRV'. "#EC NOTEXT ls_toolbar-text
    = 'LD Invoice on FCPL Reversal'(033)."#EC NOTEXT ELSE.
    ls_toolbar-function = 'CCRV'. "#EC NOTEXT ls_toolbar-text =
    'Commercial Credit Note Reversal'(034)."#EC NOTEXT ENDIF.

    IF p_fcust = abap_true. ls_toolbar-function = 'LCR2'. "#EC NOTEXT
    ls_toolbar-text = 'LD Credit Note Reversal'(032)."#EC NOTEXT ENDIF.

    ls_toolbar-butn_type = '0'. APPEND ls_toolbar TO
    e_object-\>mt_toolbar. CLEAR : ls_toolbar.

    IF p_fril = abap_true. ls_toolbar-icon = icon_cancel.
    ls_toolbar-function = 'LRV2'. "#EC NOTEXT ls_toolbar-text = 'LD
    Credit Note Reversal'(032)."#EC NOTEXT ls_toolbar-butn_type = '0'.
    APPEND ls_toolbar TO e_object-\>mt_toolbar. CLEAR : ls_toolbar.
    ENDIF.

    IF gw_qwik_flg = abap_true. ls_toolbar-icon = icon_generate.
    ls_toolbar-function = 'IRN'. "#EC NOTEXT ls_toolbar-text = 'IRN
    Status'(073)."#EC NOTEXT ls_toolbar-butn_type = '0'. APPEND
    ls_toolbar TO e_object-\>mt_toolbar. CLEAR : ls_toolbar. ENDIF.
    ENDMETHOD. "toolbar METHOD user_command.

    TYPES: BEGIN OF lty_log, unq_ref_no TYPE zunq_ref_no, invoice TYPE
    zinvoice1, status TYPE string, END OF lty_log.

    DATA:

-        lv_net_val TYPE bapikbetr,

-        lw_zsce_shortage_gt_t TYPE zsce_shortage_gt,
            lt_log TYPE TABLE OF lty_log.

-        lw_log TYPE          lty_log,

-        lt_zsce_shortage_gt_t TYPE STANDARD TABLE OF zsce_shortage_gt,

-        lt_zsce_shortage_inv TYPE STANDARD TABLE OF zsce_shortage_gt,

-        lv_tabix TYPE sy-tabix.

    DATA: lt_selected_row TYPE TABLE OF lvc_s\_row.

-        lw_selected_row LIKE LINE OF lt_selected_row,

-        lv_index TYPE sy-tabix,

-        lv_success TYPE flag,

-        lv_count TYPE i.

-   FIELD-SYMBOLS: `<lfs_zsce_shortage_gt>`{=html} TYPE
    zsce_shortage_gt." CASE e_ucomm. WHEN 'GEN'.

    IF p_fril EQ abap_true. CALL METHOD
    lcl_road_sr=\>create_invoice_ril_fcpl. ELSEIF p_rcust EQ abap_true
    OR p_fcust EQ abap_true. CALL METHOD
    lcl_road_sr=\>create_invoice_ril_cust. ELSEIF p_tfcp EQ abap_true.
    CALL METHOD lcl_road_sr=\>process_fcpl_trans. ENDIF. WHEN 'CREDIT'.
    lcl_road_sr=\>gw_flag = abap_true. CALL METHOD
    lcl_road_sr=\>create_invoice_ril_fcpl. lcl_road_sr=\>gw_flag =
    abap_false. WHEN 'FI'. CALL METHOD lcl_road_sr=\>create_fi_doc.

    WHEN 'DMS'. CALL METHOD lcl_road_sr=\>attach_pdf.

    WHEN 'LDRV' OR 'LRV2' OR 'CCRV' OR 'LCR2' OR 'LCRV'. CALL METHOD
    lcl_road_sr=\>reverse_ld_inv EXPORTING p_ucomm = e_ucomm.

    WHEN 'IRN'. IF gw_qwik_flg = abap_true. CALL METHOD
    lcl_road_sr=\>display_irn_status. ENDIF.

```{=html}
<!-- -->
```
    ENDCASE.


    REFRESH : lt_log.

ENDMETHOD. "user_command METHOD exc_tool. APPEND
cl_gui_alv_grid=\>mc_fc_find_more TO gt_tlexcl. APPEND
cl_gui_alv_grid=\>mc_fc_to_office TO gt_tlexcl. APPEND
cl_gui_alv_grid=\>mc_fc_pc_file TO gt_tlexcl. APPEND
cl_gui_alv_grid=\>mc_fc_loc_append_row TO gt_tlexcl. APPEND
cl_gui_alv_grid=\>mc_mb_view TO gt_tlexcl. APPEND
cl_gui_alv_grid=\>mc_fc_graph TO gt_tlexcl. APPEND
cl_gui_alv_grid=\>mc_fc_info TO gt_tlexcl. APPEND
cl_gui_alv_grid=\>mc_fc_check TO gt_tlexcl. APPEND
cl_gui_alv_grid=\>mc_fc_refresh TO gt_tlexcl. APPEND
cl_gui_alv_grid=\>mc_fc_loc_cut TO gt_tlexcl. APPEND
cl_gui_alv_grid=\>mc_fc_loc_copy TO gt_tlexcl. APPEND
cl_gui_alv_grid=\>mc_mb_paste TO gt_tlexcl. APPEND
cl_gui_alv_grid=\>mc_fc_loc_undo TO gt_tlexcl. APPEND
cl_gui_alv_grid=\>mc_fc_loc_insert_row TO gt_tlexcl. APPEND
cl_gui_alv_grid=\>mc_fc_loc_delete_row TO gt_tlexcl. APPEND
cl_gui_alv_grid=\>mc_fc_loc_copy_row TO gt_tlexcl. APPEND
cl_gui_alv_grid=\>mc_fc_select_all TO gt_tlexcl.

ENDMETHOD. "exc_tool METHOD create_fcat. DATA: lw_fcatlog TYPE
lvc_s\_fcat. CONSTANTS : lc_app_cust_amt TYPE lvc_fname VALUE
'APP_CUST_AMT', lc_delay_amt TYPE lvc_fname VALUE 'DELAY_AMT',
lc_short_amt TYPE lvc_fname VALUE 'SHORT_AMT', lc_cut_torn_amt TYPE
lvc_fname VALUE 'CUT_TORN_AMT', lc_sweep_amt TYPE lvc_fname VALUE
'SWEEP_AMT'. REFRESH gt_fcatlog.

    CALL FUNCTION 'LVC_FIELDCATALOG_MERGE'
      EXPORTING
        i_structure_name       = 'ZSCE_SHORTAGE'
      CHANGING
        ct_fieldcat            = gt_fcatlog
      EXCEPTIONS
        inconsistent_interface = 1
        program_error          = 2
        OTHERS                 = 3.
    IF sy-subrc <> 0.
      EXIT.
    ENDIF.


    CLEAR:gw_fcatlog.
    gw_fcatlog-fieldname = 'VTEXT'.
    gw_fcatlog-col_pos =   '7'.
    gw_fcatlog-coltext =   'Ctype Desc'.
    gw_fcatlog-scrtext_l = 'Ctype Desc'.
    gw_fcatlog-scrtext_m = 'Ctype Desc'.
    gw_fcatlog-scrtext_s = 'Ctype Desc'.
    APPEND gw_fcatlog TO gt_fcatlog.

    DELETE gt_fcatlog WHERE fieldname = 'RATE'.
    CLEAR:gw_fcatlog.
    gw_fcatlog-fieldname = 'RATE'.
    gw_fcatlog-col_pos =   '13'.
    gw_fcatlog-coltext =   'Rate'(076).
    gw_fcatlog-scrtext_l = 'Rate'(076).
    gw_fcatlog-scrtext_m = 'Rate'(076).
    gw_fcatlog-scrtext_s = 'Rate'(076).
    APPEND gw_fcatlog TO gt_fcatlog.

    DELETE gt_fcatlog WHERE fieldname = 'BUKRS'.
    CLEAR:gw_fcatlog.
    gw_fcatlog-fieldname = 'BUKRS'.
    gw_fcatlog-col_pos =   '24'.
    gw_fcatlog-coltext =   'CoCd'(080).
    gw_fcatlog-scrtext_l = 'CoCd'(080).
    gw_fcatlog-scrtext_m = 'CoCd'(080).
    gw_fcatlog-scrtext_s = 'CoCd'(080).
    APPEND gw_fcatlog TO gt_fcatlog.

    IF gw_qwik_flg = abap_true.

      CLEAR:gw_fcatlog.
      gw_fcatlog-fieldname = 'IRN_STAT_FLAG'.
      gw_fcatlog-col_pos =   '51'.
      gw_fcatlog-coltext =   'IRN Stat Flag'(074).
      gw_fcatlog-scrtext_l = 'IRN Stat Flag'(074).
      gw_fcatlog-scrtext_m = 'IRN Stat Flag'(074).
      gw_fcatlog-scrtext_s = 'IRN Stat Flag'(074).
      APPEND gw_fcatlog TO gt_fcatlog.

      CLEAR:gw_fcatlog.
      gw_fcatlog-fieldname = 'IRN_MSG'.
      gw_fcatlog-col_pos =   '52'.
      gw_fcatlog-coltext =   'IRN Msg'(075).
      gw_fcatlog-scrtext_l = 'IRN Msg'(075).
      gw_fcatlog-scrtext_m = 'IRN Msg'(075).
      gw_fcatlog-scrtext_s = 'IRN Msg'(075).
      APPEND gw_fcatlog TO gt_fcatlog.

    ENDIF.

-   IF p_tfcp = abap_true. " added by arpit RD2K9A3L6S

-    CLEAR:gw_fcatlog.

-    gw_fcatlog-fieldname = 'RO_OUTDATE'.

-    gw_fcatlog-col_pos =   '52'.

-    gw_fcatlog-coltext =   'RO_OUTDATE'.

-    gw_fcatlog-scrtext_l = 'RO_OUTDATE'.

-    gw_fcatlog-scrtext_m = 'RO_OUTDATE'.

-    gw_fcatlog-scrtext_s = 'RO_OUTDATE'.

-    APPEND gw_fcatlog TO gt_fcatlog.

-   ENDIF.

```{=html}
<!-- -->
```
    IF p_fril EQ abap_true.
      DELETE gt_fcatlog WHERE fieldname = 'SHORTAGE_QTY'.
      DELETE gt_fcatlog WHERE fieldname = 'SHORTAGE_UOM'.
      DELETE gt_fcatlog WHERE fieldname = 'RECOVERY_VAL'.
      DELETE gt_fcatlog WHERE fieldname = 'RECOVERY_CURR'.
      DELETE gt_fcatlog WHERE fieldname = 'ZZSERV_PLANT'.
      DELETE gt_fcatlog WHERE fieldname = 'FI_DOC1'.
      DELETE gt_fcatlog WHERE fieldname = 'UNIQUE_REF_NO'.
      DELETE gt_fcatlog WHERE fieldname = 'INVOICE3'.
      DELETE gt_fcatlog WHERE fieldname = 'ACCOUNT_DOC4'.
      DELETE gt_fcatlog WHERE fieldname = 'GST_INV_NO'.
      DELETE gt_fcatlog WHERE fieldname = 'INVOICE_DT'.
      DELETE gt_fcatlog WHERE fieldname = 'INVOICE_AMT'.
      DELETE gt_fcatlog WHERE fieldname = 'VTWEG'.
      DELETE gt_fcatlog WHERE fieldname = 'KUNRG'.

-    DELETE gt_fcatlog WHERE fieldname = 'NAME1'.

        CALL METHOD lcl_road_sr=>arrange_fields.

    ELSEIF p_tfcp EQ abap_true. DELETE gt_fcatlog WHERE fieldname =
    'FCPL_BY_RIL'. DELETE gt_fcatlog WHERE fieldname = 'FI_DOC2'. DELETE
    gt_fcatlog WHERE fieldname = 'CUST_CREDIT_AMT'. DELETE gt_fcatlog
    WHERE fieldname = 'UNIQUE_REF_NO2'. DELETE gt_fcatlog WHERE
    fieldname = 'INVOICE2'. DELETE gt_fcatlog WHERE fieldname =
    'INVOICE3'. DELETE gt_fcatlog WHERE fieldname = 'SPART'. DELETE
    gt_fcatlog WHERE fieldname = 'WERKS'. DELETE gt_fcatlog WHERE
    fieldname = 'PRCTR'.

-    DELETE gt_fcatlog WHERE fieldname = 'RO_OUTDATE'.
        DELETE gt_fcatlog WHERE fieldname = 'ACCOUNT_DOC2'.
        DELETE gt_fcatlog WHERE fieldname = 'ACCOUNT_DOC3'.
        DELETE gt_fcatlog WHERE fieldname = 'ACCOUNT_DOC4'.
        DELETE gt_fcatlog WHERE fieldname = 'GST_INV_NO'.
        DELETE gt_fcatlog WHERE fieldname = 'INVOICE_DT'.
        DELETE gt_fcatlog WHERE fieldname = 'INVOICE_AMT'.
        DELETE gt_fcatlog WHERE fieldname = 'VTWEG'.
        DELETE gt_fcatlog WHERE fieldname = 'KUNRG'.

-    DELETE gt_fcatlog WHERE fieldname = 'NAME1'.

        CALL METHOD lcl_road_sr=>arrange_fields.

    ELSEIF p_rcust EQ abap_true OR p_fcust EQ abap_true.

        IF p_fcust EQ abap_true.
          DELETE gt_fcatlog WHERE fieldname = 'INVOICE2'.
          DELETE gt_fcatlog WHERE fieldname = 'ACCOUNT_DOC2 '.
          DELETE gt_fcatlog WHERE fieldname = 'FCPL_BY_RIL'.
          DELETE gt_fcatlog WHERE fieldname = 'ACCOUNT_DOC3'.
          DELETE gt_fcatlog WHERE fieldname = 'RECOVERY_CURR'.
        ELSEIF p_rcust EQ abap_true.
          DELETE gt_fcatlog WHERE fieldname = 'GST_INV_NO'.
          DELETE gt_fcatlog WHERE fieldname = 'INVOICE_DT'.
          DELETE gt_fcatlog WHERE fieldname = 'INVOICE_AMT'.
        ENDIF.

        DELETE gt_fcatlog WHERE fieldname = 'SHIP_TO_PARTY'.
        DELETE gt_fcatlog WHERE fieldname = 'FI_DOC2'.
        DELETE gt_fcatlog WHERE fieldname = 'UNIQUE_REF_NO2 '.
        DELETE gt_fcatlog WHERE fieldname = 'UNIQUE_REF_NO'.
        DELETE gt_fcatlog WHERE fieldname = 'SHORTAGE_QTY'.
        DELETE gt_fcatlog WHERE fieldname = 'SHORTAGE_UOM'.
        DELETE gt_fcatlog WHERE fieldname = 'FI_DOC1'.
        DELETE gt_fcatlog WHERE fieldname = 'RECOVERY_VAL'.

-    DELETE gt_fcatlog WHERE fieldname = 'RECOVERY_CURR'.
        DELETE gt_fcatlog WHERE fieldname = 'ZZSERV_PLANT'.
        DELETE gt_fcatlog WHERE fieldname = 'PRCTR'.
        DELETE gt_fcatlog WHERE fieldname = 'WERKS'.
        CALL METHOD lcl_road_sr=>arrange_fields.

    ENDIF.

    DELETE gt_fcatlog WHERE fieldname = 'ERDAT'. DELETE gt_fcatlog WHERE
    fieldname = 'ERZET'. DELETE gt_fcatlog WHERE fieldname = 'ERNAM'.
    DELETE gt_fcatlog WHERE fieldname = 'CHRG_CODE'.

    ENDMETHOD. "create_fcat

    METHOD road_sales_inv_fetch_data.

    TYPES: BEGIN OF lty_ref, tknum TYPE tknum, unq_ref_no TYPE
    zunq_ref_no, remarks TYPE z1remark, indicator TYPE char1, END OF
    lty_ref.

    TYPES: BEGIN OF lty_vbrp, vbeln TYPE vbeln_vf, spart TYPE spart,
    werks TYPE werks_d, prctr TYPE prctr, END OF lty_vbrp,

             BEGIN OF lty_t001w,
             werks TYPE werks_d,
             regio TYPE regio,
             END OF lty_t001w,

             BEGIN OF lty_yrtladrc,
             addrnumber TYPE zaddrnumber,
             date_from TYPE ad_date_fr,
             nation TYPE ad_nation,
             name1 TYPE zad_name1_75,
             END OF lty_yrtladrc,

             BEGIN OF lty_region,
             regio TYPE regio,
             addrnumber TYPE zaddrnumber,
             END OF lty_region,

             BEGIN OF lty_bkpf,
             bukrs TYPE bukrs,
             belnr TYPE belnr_d,
             gjahr TYPE gjahr,
             xblnr TYPE xblnr1,
             END OF lty_bkpf,

             BEGIN OF lty_vbrk,
             vbeln TYPE vbeln_vf,
             inco1 TYPE inco1,
             END OF lty_vbrk,

             BEGIN OF lty_lips,
             vbeln TYPE   vbeln_vl,
             matnr TYPE   matnr,
             werks TYPE werks_d,
             END OF lty_lips,

             BEGIN OF lty_mara,
             matnr TYPE matnr,
             spart TYPE spart,
             END OF lty_mara,

             BEGIN OF lty_mseg,
             mblnr TYPE mblnr,
             prctr TYPE prctr,
             END OF lty_mseg,

             BEGIN OF lty_lfa1,
             lifnr  TYPE lifnr,
             name1 TYPE name1_gp,
             END OF   lty_lfa1..

    DATA: lt_region TYPE TABLE OF lty_region, lw_region TYPE lty_region,
    lt_lfa1 TYPE TABLE OF lty_lfa1, lw_lfa1 TYPE lty_lfa1.

    DATA: "lt_final TYPE TABLE OF lty_final, lw_final TYPE lty_final,
    lw_final_temp TYPE lty_final, lt_xblnr TYPE TABLE OF xblnr1, lt_vbrk
    TYPE TABLE OF lty_vbrk, lw_vbrk TYPE lty_vbrk, lt_vbrp TYPE TABLE OF
    lty_vbrp, lt_vbrp_t TYPE TABLE OF lty_vbrp, lt_regio TYPE TABLE OF
    lty_t001w, lw_regio TYPE lty_t001w, lt_bkpf TYPE TABLE OF lty_bkpf,
    lw_bkpf TYPE lty_bkpf, lt_yrtladrc TYPE TABLE OF lty_yrtladrc,
    lw_yrtladrc TYPE lty_yrtladrc, lw_vbrp TYPE lty_vbrp, lw_flag TYPE
    char1, lt_ref TYPE TABLE OF lty_ref, lw_lifnr TYPE lifnr, lw_prctr
    TYPE prctr, lw_ref TYPE lty_ref, lt_shortage_gt_t TYPE TABLE OF
    zsce_shortage_gt, lt_shortage_gt_l TYPE TABLE OF zsce_shortage_gt,
    lw_shortage TYPE zsce_shortage_gt, lt_lips TYPE TABLE OF lty_lips,
    lw_lips TYPE lty_lips, lt_mara TYPE TABLE OF lty_mara, lw_mara TYPE
    lty_mara, lt_mseg TYPE TABLE OF lty_mseg, lw_mseg TYPE lty_mseg,
    lt_chrg_code TYPE RANGE OF kschl, lw_chrg_code LIKE LINE OF
    lt_chrg_code.

    FIELD-SYMBOLS: `<lfs_trns>`{=html} LIKE LINE OF s_transp,
    `<lfs_final>`{=html} LIKE LINE OF gt_final.

    REFRESH gt_final.

    IF s_date\[\] IS INITIAL. MESSAGE 'Date should not be initial'(035)
    TYPE 'S' DISPLAY LIKE 'E'. "#EC NOTEXT

-    LEAVE TO SCREEN sy-dynnr.

-    RETURN.
        CLEAR:gv_flg. gv_flg = 'X'.
        EXIT.

    ENDIF.

    LOOP AT s_transp ASSIGNING `<lfs_trns>`{=html}. CALL FUNCTION
    'CONVERSION_EXIT_ALPHA_INPUT' EXPORTING input =
    `<lfs_trns>`{=html}-low IMPORTING output = `<lfs_trns>`{=html}-low.
    ENDLOOP.

    REFRESH gt_zsce_shortage_gt.

    IF p_petc = abap_true. IF p_rsr_o = 'X'. SELECT \* FROM
    zsce_shortage_gt CLIENT SPECIFIED INTO TABLE gt_zsce_shortage_gt
    WHERE mandt = sy-mandt AND lifnr IN s_transp AND ro_outdate IN
    s_date AND scrtype IN ('OBRO',' '). ELSEIF p_rsr_i = 'X'. SELECT \*
    FROM zsce_shortage_gt CLIENT SPECIFIED INTO TABLE
    gt_zsce_shortage_gt WHERE mandt = sy-mandt AND lifnr IN s_transp AND
    ro_outdate IN s_date AND scrtype = 'INRO'. ELSE. SELECT \* FROM
    zsce_shortage_gt CLIENT SPECIFIED INTO TABLE gt_zsce_shortage_gt
    WHERE mandt = sy-mandt AND lifnr IN s_transp AND ro_outdate IN
    s_date. ENDIF. ELSE. SELECT \* FROM zsce_shortage_gt CLIENT
    SPECIFIED INTO TABLE gt_zsce_shortage_gt WHERE mandt = sy-mandt AND
    lifnr IN s_transp AND ro_outdate IN s_date. ENDIF.

    IF sy-subrc EQ 0. IF p_cgr = abap_true. lw_chrg_code-sign = 'I'.
    lw_chrg_code-option = 'EQ'. lw_chrg_code-low = 'YGAS'. APPEND
    lw_chrg_code TO lt_chrg_code. CLEAR : lw_chrg_code-low.
    lw_chrg_code-low = 'YRAR'. APPEND lw_chrg_code TO lt_chrg_code.
    CLEAR : lw_chrg_code.

-      DELETE gt_zsce_shortage_gt  WHERE chrg_code NE 'YGAS'.
          DELETE gt_zsce_shortage_gt  WHERE chrg_code NOT IN lt_chrg_code.
          IF gt_zsce_shortage_gt IS INITIAL.
            MESSAGE 'No data found'(022) TYPE 'S' DISPLAY LIKE 'E'.
            CLEAR:gv_flg. gv_flg = 'X'.
            EXIT.
          ENDIF.
        ENDIF.
        "ADDED BY P10068208 CD 8053208 TR  RD2K9A3BNU
        IF p_ubil = abap_true.
          DELETE gt_zsce_shortage_gt  WHERE chrg_code NE 'YUNB'.
          IF gt_zsce_shortage_gt IS INITIAL.
            MESSAGE 'No data found'(022) TYPE 'S' DISPLAY LIKE 'E'.
            CLEAR:gv_flg. gv_flg = 'X'.
            EXIT.
          ENDIF.
        ENDIF.
        "ADDED BY P10068208 CD 8053208 TR  RD2K9A3BNU

        SORT gt_zsce_shortage_gt BY bill_doc_no.

    ELSE. MESSAGE 'No data found for given query'(036) TYPE 'S' DISPLAY
    LIKE 'E'. "#EC NOTEXT

-    LEAVE TO SCREEN sy-dynnr.

-    RETURN.
        CLEAR:gv_flg. gv_flg = 'X'.
        EXIT.

    ENDIF.

    "@ Fetch Accounting document no. based on invoice no. LOOP AT
    gt_zsce_shortage_gt INTO lw_shortage. IF lw_shortage-invoice1 IS NOT
    INITIAL. APPEND lw_shortage-invoice1 TO lt_xblnr. ENDIF.

        IF lw_shortage-invoice2 IS NOT INITIAL.
          APPEND lw_shortage-invoice2 TO lt_xblnr.
        ENDIF.

        IF lw_shortage-fcpl_by_ril IS NOT INITIAL.
          APPEND lw_shortage-fcpl_by_ril TO lt_xblnr.
        ENDIF.
        CLEAR lw_shortage.

    ENDLOOP.

    SORT lt_xblnr BY table_line. DELETE ADJACENT DUPLICATES FROM
    lt_xblnr COMPARING table_line. IF lt_xblnr IS NOT INITIAL. SELECT
    bukrs belnr gjahr xblnr FROM bkpf CLIENT SPECIFIED INTO TABLE
    lt_bkpf FOR ALL ENTRIES IN lt_xblnr WHERE mandt = sy-mandt AND xblnr
    = lt_xblnr-table_line AND blart IN ('RV','DW'). "'AV'. IF sy-subrc
    EQ 0. SORT lt_bkpf BY xblnr. ENDIF. ENDIF. REFRESH lt_xblnr.

    "@ Fetch incoterm REFRESH lt_shortage_gt_t. lt_shortage_gt_t =
    gt_zsce_shortage_gt. SORT lt_shortage_gt_t BY bill_doc_no. DELETE
    lt_shortage_gt_t WHERE bill_doc_no IS INITIAL. DELETE ADJACENT
    DUPLICATES FROM lt_shortage_gt_t COMPARING bill_doc_no. IF
    lt_shortage_gt_t IS NOT INITIAL. SELECT vbeln inco1 FROM vbrk CLIENT
    SPECIFIED INTO TABLE lt_vbrk FOR ALL ENTRIES IN lt_shortage_gt_t
    WHERE mandt = sy-mandt AND vbeln = lt_shortage_gt_t-bill_doc_no. IF
    sy-subrc EQ 0. SORT lt_vbrk BY vbeln. ENDIF. ENDIF. REFRESH
    lt_shortage_gt_t.

    IF s_mfgrp IS NOT INITIAL. CALL METHOD
    lcl_road_sr=\>filter_shipment. ENDIF.

    IF gt_zsce_shortage_gt IS INITIAL. MESSAGE 'No data found for given
    query'(036) TYPE 'S' DISPLAY LIKE 'E'. "#EC NOTEXT

-    LEAVE TO SCREEN sy-dynnr.

-    RETURN.
        CLEAR:gv_flg. gv_flg = 'X'.
        EXIT.

    ENDIF.

    lt_shortage_gt_t = gt_zsce_shortage_gt. DELETE lt_shortage_gt_t
    WHERE bill_doc_no IS INITIAL. DELETE ADJACENT DUPLICATES FROM
    lt_shortage_gt_t COMPARING bill_doc_no. IF lt_shortage_gt_t IS NOT
    INITIAL. SELECT vbeln spart werks prctr FROM vbrp CLIENT SPECIFIED
    INTO TABLE lt_vbrp FOR ALL ENTRIES IN lt_shortage_gt_t WHERE mandt =
    sy-mandt AND vbeln = lt_shortage_gt_t-bill_doc_no. IF sy-subrc EQ 0.
    SORT lt_vbrp BY vbeln. ENDIF.

    ENDIF. REFRESH lt_shortage_gt_t.

    lt_shortage_gt_l = gt_zsce_shortage_gt. DELETE lt_shortage_gt_l
    WHERE vbeln IS INITIAL. DELETE ADJACENT DUPLICATES FROM
    lt_shortage_gt_l COMPARING vbeln.

    IF lt_shortage_gt_l\[\] IS NOT INITIAL. SELECT vbeln matnr werks
    FROM lips CLIENT SPECIFIED INTO TABLE lt_lips FOR ALL ENTRIES IN
    lt_shortage_gt_l WHERE mandt = sy-mandt AND vbeln =
    lt_shortage_gt_l-vbeln. IF sy-subrc EQ 0. SORT lt_lips BY vbeln.
    ENDIF.

        IF  lt_lips[] IS NOT INITIAL.
          SELECT matnr spart
            FROM mara CLIENT SPECIFIED
            INTO TABLE lt_mara
            FOR ALL ENTRIES IN lt_lips
            WHERE mandt =  sy-mandt
            AND matnr = lt_lips-matnr.

          IF sy-subrc EQ 0.
            SORT lt_mara BY matnr.
          ENDIF.
        ENDIF.

        DELETE lt_shortage_gt_l WHERE bill_doc_no IS INITIAL.
        DELETE ADJACENT DUPLICATES FROM lt_shortage_gt_l COMPARING bill_doc_no.

        SELECT mblnr prctr
           FROM mseg CLIENT SPECIFIED
           INTO TABLE lt_mseg
           FOR ALL ENTRIES IN lt_shortage_gt_l
           WHERE  mandt =  sy-mandt
           AND   mblnr = lt_shortage_gt_l-bill_doc_no.

    ENDIF.

    "@ Fetch region lt_vbrp_t = lt_vbrp. SORT lt_vbrp_t BY werks. DELETE
    ADJACENT DUPLICATES FROM lt_vbrp_t COMPARING werks. IF lt_vbrp_t IS
    NOT INITIAL. SELECT werks regio FROM t001w CLIENT SPECIFIED INTO
    TABLE lt_regio FOR ALL ENTRIES IN lt_vbrp_t WHERE mandt = sy-mandt
    AND werks = lt_vbrp_t-werks. IF sy-subrc EQ 0. SORT lt_regio BY
    werks. ENDIF. ENDIF. REFRESH lt_vbrp_t.

    "@ Fetch plant LOOP AT lt_regio INTO lw_regio. CONCATENATE: 'RIL'
    lw_regio-regio INTO lw_region-addrnumber. lw_region-regio =
    lw_regio-regio. APPEND lw_region TO lt_region. CLEAR lw_region.
    ENDLOOP.

    SORT lt_region BY addrnumber. DELETE lt_region WHERE addrnumber IS
    INITIAL. DELETE ADJACENT DUPLICATES FROM lt_region COMPARING
    addrnumber. IF lt_region IS NOT INITIAL. SELECT addrnumber date_from
    nation name1 FROM yrtladrc CLIENT SPECIFIED INTO TABLE lt_yrtladrc
    FOR ALL ENTRIES IN lt_region WHERE client = sy-mandt AND addrnumber
    = lt_region-addrnumber. IF sy-subrc EQ 0 . SORT lt_yrtladrc BY
    addrnumber. ENDIF. ENDIF.

    SORT: lt_regio BY werks, lt_region BY regio, lt_yrtladrc BY
    addrnumber, lt_mseg BY mblnr.

    LOOP AT gt_zsce_shortage_gt INTO lw_shortage .

        IF p_rsr_i EQ abap_false.          "and LW_SHORTAGE-CHRG_CODE <> 'ZCSD'.
          READ TABLE lt_vbrk INTO lw_vbrk WITH KEY vbeln = lw_shortage-bill_doc_no BINARY SEARCH.
          IF sy-subrc EQ 0 AND lw_vbrk-inco1 NE 'FRB'.
            lw_final-incoterm = lw_vbrk-inco1.
          ELSE.
            CLEAR: lw_shortage,lw_final.
            CONTINUE.
          ENDIF.
        ENDIF.

        IF p_rsr_i EQ abap_true AND lw_shortage-chrg_code <> 'ZCSD' AND lw_shortage-chrg_code <> 'ZCTD'.
          READ TABLE lt_vbrk INTO lw_vbrk WITH KEY vbeln = lw_shortage-bill_doc_no BINARY SEARCH.
          IF sy-subrc EQ 0 AND lw_vbrk-inco1 NE 'FRB'.
            lw_final-incoterm = lw_vbrk-inco1.
          ELSE.
            CLEAR: lw_shortage,lw_final.
            CONTINUE.
          ENDIF.
        ENDIF.

        MOVE-CORRESPONDING lw_shortage TO lw_final.

        READ TABLE lt_vbrp INTO lw_vbrp WITH KEY vbeln = lw_shortage-bill_doc_no BINARY SEARCH.
        IF sy-subrc EQ 0.
          lw_final-spart = lw_vbrp-spart.
          READ TABLE lt_regio INTO lw_regio WITH KEY werks = lw_vbrp-werks BINARY SEARCH.
          IF sy-subrc EQ 0.
            READ TABLE lt_region INTO lw_region WITH KEY regio = lw_regio-regio BINARY SEARCH.
            IF sy-subrc EQ 0.
              READ TABLE lt_yrtladrc INTO lw_yrtladrc WITH KEY addrnumber = lw_region-addrnumber
                                                                        BINARY SEARCH.
              IF sy-subrc EQ 0.
                lw_final-werks = lw_yrtladrc-name1.
              ENDIF.
            ENDIF.
          ENDIF.
          lw_final-prctr = lw_vbrp-prctr.
        ENDIF.

        READ TABLE lt_lips INTO lw_lips WITH KEY vbeln = lw_shortage-vbeln BINARY SEARCH.
        IF sy-subrc EQ 0 AND lw_shortage-scrtype = 'INRO'.
          lw_final-werks = lw_lips-werks.
          READ TABLE lt_mara INTO lw_mara WITH KEY matnr =  lw_lips-matnr BINARY SEARCH.
          IF sy-subrc EQ 0.
            lw_final-spart = lw_mara-spart.
          ENDIF.
        ENDIF.

        READ TABLE lt_mseg INTO lw_mseg WITH KEY  mblnr = lw_shortage-bill_doc_no BINARY SEARCH.
        IF sy-subrc = 0 AND lw_shortage-scrtype = 'INRO'.
          lw_final-prctr = lw_mseg-prctr.
        ENDIF.

        READ TABLE lt_bkpf INTO lw_bkpf WITH KEY xblnr = lw_shortage-invoice1 BINARY SEARCH.
        IF sy-subrc EQ 0.
          lw_final-account_doc1 = lw_bkpf-belnr.
        ENDIF.

        READ TABLE lt_bkpf INTO lw_bkpf WITH KEY xblnr = lw_shortage-invoice2 BINARY SEARCH.
        IF sy-subrc EQ 0.
          lw_final-account_doc2 = lw_bkpf-belnr.
        ENDIF.

        READ TABLE lt_bkpf INTO lw_bkpf WITH KEY xblnr = lw_shortage-fcpl_by_ril BINARY SEARCH.
        IF sy-subrc EQ 0.
          lw_final-account_doc3 = lw_bkpf-belnr.
        ENDIF.

        APPEND lw_final TO gt_final.
        CLEAR lw_final.

    ENDLOOP.

    SORT gt_final BY spart werks prctr.

    " Build unique reference no = vendor + service Plant + date(month)
    SORT gt_final BY lifnr tknum. REFRESH lt_ref.

    LOOP AT gt_final INTO lw_final WHERE unique_ref_no2 IS INITIAL.
    lw_final_temp = lw_final. AT END OF tknum. "#EC AT_LOOP_WH IF
    lw_final_temp-spart IS INITIAL OR lw_final_temp-werks IS INITIAL OR
    lw_final_temp-prctr IS INITIAL. CONCATENATE: 'Division or Plant or
    Profit center should not be initial for vendor:'(037)"#EC NOTEXT
    lw_final_temp-lifnr INTO lw_ref-remarks SEPARATED BY space.
    lw_ref-indicator = abap_true. ENDIF.

          CALL FUNCTION 'CONVERSION_EXIT_ALPHA_OUTPUT'
            EXPORTING
              input  = lw_final_temp-lifnr
            IMPORTING
              output = lw_lifnr.

          CALL FUNCTION 'CONVERSION_EXIT_ALPHA_OUTPUT'
            EXPORTING
              input  = lw_final_temp-prctr
            IMPORTING
              output = lw_prctr.


          IF  p_petc = abap_true.
            CONCATENATE: lw_lifnr '-' gc_ptc '-'  lw_final_temp-spart '-'
                         lw_final_temp-werks '-' lw_prctr '-'
                         lw_final_temp-ro_outdate+4(2) '-' lw_final_temp-ro_outdate+0(4)
                         INTO lw_ref-unq_ref_no.
          ELSEIF p_rnm = abap_true.
            CONCATENATE: lw_lifnr '-' gc_rnm '-'  lw_final_temp-spart '-'
                       lw_final_temp-werks '-' lw_prctr '-'
                       lw_final_temp-ro_outdate+4(2) '-' lw_final_temp-ro_outdate+0(4)
                       INTO lw_ref-unq_ref_no.
          ENDIF.
          lw_ref-tknum = lw_final_temp-tknum.
          APPEND lw_ref TO lt_ref.
          CLEAR lw_ref.
        ENDAT.
        CLEAR: lw_final_temp,lw_final,lw_lifnr,lw_prctr.

    ENDLOOP.

    IF gt_final IS NOT INITIAL.

        SELECT lifnr name1 FROM lfa1
            INTO TABLE lt_lfa1 FOR
           ALL ENTRIES IN  gt_final
           WHERE lifnr = gt_final-lifnr.
        IF sy-subrc = 0.
          SORT lt_lfa1 BY lifnr.
        ENDIF.

        CLEAR:gt_final_temp.
        gt_final_temp = gt_final.
        SORT gt_final_temp BY chrg_code.
        DELETE gt_final_temp WHERE chrg_code IS INITIAL.
        DELETE ADJACENT DUPLICATES FROM gt_final_temp COMPARING chrg_code.

        IF  gt_final_temp  IS NOT INITIAL.

          SELECT spras
                 kvewe
                 kappl
                 kschl
                 vtext
                 FROM t685t
                 INTO TABLE gt_t685t
                 FOR ALL ENTRIES IN gt_final_temp
                 WHERE  spras = sy-langu
                 AND  kvewe = 'A'
                 AND  kappl = 'F'
                 AND  kschl = gt_final_temp-chrg_code.
          IF sy-subrc = 0.
            SORT  gt_t685t BY  kschl.
          ENDIF.

          SELECT  name
                  numb
                  kschl
                  remarks
                  FROM zlog_stlmntvr
                  INTO TABLE gt_cond_desc
                  WHERE name = 'ZSCE_LD_CONDITIONS_DESC'
                  AND   active = abap_true.
          IF sy-subrc = 0.
            SORT gt_cond_desc BY kschl.
          ENDIF.

        ENDIF.


        LOOP AT gt_final ASSIGNING <lfs_final>.
          READ TABLE lt_lfa1 INTO lw_lfa1 WITH KEY lifnr = <lfs_final>-lifnr BINARY SEARCH.
          IF sy-subrc = 0.
            <lfs_final>-name1 = lw_lfa1-name1.
          ENDIF.
          READ TABLE gt_t685t INTO gw_t685t WITH KEY kschl = <lfs_final>-chrg_code BINARY SEARCH.
          IF sy-subrc = 0.
            <lfs_final>-vtext = gw_t685t-vtext.
          ELSE.
            READ TABLE gt_cond_desc INTO gw_cond_desc WITH KEY kschl = <lfs_final>-chrg_code BINARY SEARCH.
            IF sy-subrc = 0.
              <lfs_final>-vtext = gw_cond_desc-remarks.
            ENDIF.
          ENDIF.
          CLEAR:lw_final.
        ENDLOOP.

    ENDIF.

    SORT lt_ref BY tknum indicator.

    IF lt_ref IS NOT INITIAL. LOOP AT gt_final ASSIGNING
    `<lfs_final>`{=html} WHERE unique_ref_no2 IS INITIAL. READ TABLE
    lt_ref INTO lw_ref WITH KEY tknum = `<lfs_final>`{=html}-tknum
    indicator = abap_false. IF sy-subrc EQ 0.
    `<lfs_final>`{=html}-unique_ref_no2 = lw_ref-unq_ref_no.

            UPDATE zsce_shortage_gt SET unique_ref_no2 = <lfs_final>-unique_ref_no2
                                                   WHERE lifnr = <lfs_final>-lifnr
                                                   AND   tknum = <lfs_final>-tknum
                                                   AND   vbeln = <lfs_final>-vbeln
                                                   AND   bill_doc_no = <lfs_final>-bill_doc_no.

            IF sy-subrc EQ 0.
              lw_flag = abap_true.
            ENDIF.
          ENDIF.
        ENDLOOP.

    ENDIF.

    IF lw_flag EQ abap_true. COMMIT WORK. CLEAR lw_flag. ENDIF.

    SORT gt_final BY lifnr unique_ref_no2.

    REFRESH : lt_regio, lt_region, lt_yrtladrc,lt_bkpf.

    IF gt_final\[\] IS INITIAL. MESSAGE 'No data found'(022) TYPE 'S'
    DISPLAY LIKE 'E'. CLEAR:gv_flg. gv_flg = 'X'. EXIT. ENDIF.

    ENDMETHOD. "road_sales_inv_fetch_data METHOD
    road_sales_inv_fetch_qwik_data.

    TYPES: BEGIN OF lty_ref, tknum TYPE tknum, unq_ref_no TYPE
    zunq_ref_no, remarks TYPE z1remark, indicator TYPE char1, END OF
    lty_ref.

    TYPES: BEGIN OF lty_vbrp, vbeln TYPE vbeln_vf, spart TYPE spart,
    werks TYPE werks_d, prctr TYPE prctr, END OF lty_vbrp,

             BEGIN OF lty_t001w,
             werks TYPE werks_d,
             regio TYPE regio,
             END OF lty_t001w,

             BEGIN OF lty_yrtladrc,
             addrnumber TYPE zaddrnumber,
             date_from TYPE ad_date_fr,
             nation TYPE ad_nation,
             name1 TYPE zad_name1_75,
             END OF lty_yrtladrc,

             BEGIN OF lty_region,
             regio TYPE regio,
             addrnumber TYPE zaddrnumber,
             END OF lty_region,

             BEGIN OF lty_bkpf,
             bukrs TYPE bukrs,
             belnr TYPE belnr_d,
             gjahr TYPE gjahr,
             xblnr TYPE xblnr1,
             END OF lty_bkpf,

             BEGIN OF lty_vbrk,
             vbeln TYPE vbeln_vf,
             inco1 TYPE inco1,
             END OF lty_vbrk,

             BEGIN OF lty_lips,
             vbeln TYPE   vbeln_vl,
             matnr TYPE   matnr,
             werks TYPE werks_d,
             END OF lty_lips,

             BEGIN OF lty_mara,
             matnr TYPE matnr,
             spart TYPE spart,
             END OF lty_mara,

             BEGIN OF lty_mseg,
             mblnr TYPE mblnr,
             prctr TYPE prctr,
             END OF lty_mseg,

             BEGIN OF lty_lfa1,
             lifnr  TYPE lifnr,
             name1 TYPE name1_gp,
             END OF   lty_lfa1..

    DATA: lt_region TYPE TABLE OF lty_region, lw_region TYPE lty_region,
    lt_lfa1 TYPE TABLE OF lty_lfa1, lw_lfa1 TYPE lty_lfa1.

    DATA: "lt_final TYPE TABLE OF lty_final, lw_final TYPE lty_final,
    lw_final_temp TYPE lty_final, lt_xblnr TYPE TABLE OF xblnr1, lt_vbrk
    TYPE TABLE OF lty_vbrk, lw_vbrk TYPE lty_vbrk, lt_vbrp TYPE TABLE OF
    lty_vbrp, lt_vbrp_t TYPE TABLE OF lty_vbrp, lt_regio TYPE TABLE OF
    lty_t001w, lw_regio TYPE lty_t001w, lt_bkpf TYPE TABLE OF lty_bkpf,
    lw_bkpf TYPE lty_bkpf, lt_yrtladrc TYPE TABLE OF lty_yrtladrc,
    lw_yrtladrc TYPE lty_yrtladrc, lw_vbrp TYPE lty_vbrp, lw_flag TYPE
    char1, lt_ref TYPE TABLE OF lty_ref, lw_lifnr TYPE lifnr, lw_prctr
    TYPE prctr, lw_ref TYPE lty_ref, lt_shortage_gt_t TYPE TABLE OF
    zsce_shortage_gt, lt_shortage_gt_l TYPE TABLE OF zsce_shortage_gt,
    lw_shortage TYPE zsce_shortage_gt, lt_lips TYPE TABLE OF lty_lips,
    lw_lips TYPE lty_lips, lt_mara TYPE TABLE OF lty_mara, lw_mara TYPE
    lty_mara, lt_mseg TYPE TABLE OF lty_mseg, lw_mseg TYPE lty_mseg,
    lt_chrg_code TYPE RANGE OF kschl, lw_chrg_code LIKE LINE OF
    lt_chrg_code.

    FIELD-SYMBOLS: `<lfs_trns>`{=html} LIKE LINE OF s_transp,
    `<lfs_final>`{=html} LIKE LINE OF gt_final.

    DATA: lt_ref_ip TYPE TABLE OF lty_ref, lw_ref_ip TYPE lty_ref,
    lt_ref_op TYPE TABLE OF lty_ref, lw_ref_op TYPE lty_ref.

    REFRESH gt_final.

    IF s_date\[\] IS INITIAL. MESSAGE 'Date should not be initial'(035)
    TYPE 'S' DISPLAY LIKE 'E'. "#EC NOTEXT

-    LEAVE TO SCREEN sy-dynnr.

-    RETURN.
        CLEAR:gv_flg. gv_flg = 'X'.
        EXIT.

    ENDIF.

    LOOP AT s_transp ASSIGNING `<lfs_trns>`{=html}. CALL FUNCTION
    'CONVERSION_EXIT_ALPHA_INPUT' EXPORTING input =
    `<lfs_trns>`{=html}-low IMPORTING output = `<lfs_trns>`{=html}-low.
    ENDLOOP.

    REFRESH gt_zsce_shortage_gt.

    IF p_petc = abap_true. IF p_rsr_o = 'X'. SELECT \* FROM
    zsce_shortage_gt CLIENT SPECIFIED INTO TABLE gt_zsce_shortage_gt
    WHERE mandt = sy-mandt AND lifnr IN s_transp AND ro_outdate IN
    s_date AND scrtype IN ('OBRO',' '). ELSEIF p_rsr_i = abap_true.
    SELECT \* FROM zsce_shortage_gt CLIENT SPECIFIED INTO TABLE
    gt_zsce_shortage_gt WHERE mandt = sy-mandt AND lifnr IN s_transp AND
    ro_outdate IN s_date AND scrtype = 'INRO'. ELSE. SELECT \* FROM
    zsce_shortage_gt CLIENT SPECIFIED INTO TABLE gt_zsce_shortage_gt
    WHERE mandt = sy-mandt AND lifnr IN s_transp AND ro_outdate IN
    s_date. ENDIF. ELSE. SELECT \* FROM zsce_shortage_gt CLIENT
    SPECIFIED INTO TABLE gt_zsce_shortage_gt WHERE mandt = sy-mandt AND
    lifnr IN s_transp AND ro_outdate IN s_date. ENDIF.

    IF sy-subrc EQ 0. IF p_cgr = abap_true. lw_chrg_code-sign = 'I'.
    lw_chrg_code-option = 'EQ'. lw_chrg_code-low = 'YGAS'. APPEND
    lw_chrg_code TO lt_chrg_code. CLEAR : lw_chrg_code-low.
    lw_chrg_code-low = 'YRAR'. APPEND lw_chrg_code TO lt_chrg_code.
    CLEAR : lw_chrg_code.

-      DELETE gt_zsce_shortage_gt  WHERE chrg_code NE 'YGAS'.
          DELETE gt_zsce_shortage_gt  WHERE chrg_code NOT IN lt_chrg_code.
          IF gt_zsce_shortage_gt IS INITIAL.
            MESSAGE 'No data found'(022) TYPE 'S' DISPLAY LIKE 'E'.
            CLEAR:gv_flg. gv_flg = 'X'.
            EXIT.
          ENDIF.
        ENDIF.


        "ADDED BY P10068208 CD 8053208 TR  RD2K9A3BNU
        IF p_ubil = abap_true.
          DELETE gt_zsce_shortage_gt  WHERE chrg_code NE 'YUNB'.
          IF gt_zsce_shortage_gt IS INITIAL.
            MESSAGE 'No data found'(022) TYPE 'S' DISPLAY LIKE 'E'.
            CLEAR:gv_flg. gv_flg = 'X'.
            EXIT.
          ENDIF.
        ENDIF.
        "ADDED BY P10068208 CD 8053208 TR  RD2K9A3BNU
        "ADDED BY Rahul Lal CD 8053208 TR  RD2K9A3BNU
        IF p_rsr_o = abap_true OR p_rsr_i = abap_true.
          DELETE gt_zsce_shortage_gt  WHERE chrg_code EQ 'YUNB'.
          DELETE gt_zsce_shortage_gt  WHERE chrg_code EQ 'YGAS'.
          DELETE gt_zsce_shortage_gt  WHERE chrg_code EQ 'YRAR'.
          IF gt_zsce_shortage_gt IS INITIAL.
            MESSAGE 'No data found'(022) TYPE 'S' DISPLAY LIKE 'E'.
            CLEAR:gv_flg. gv_flg = 'X'.
            EXIT.
          ENDIF.
        ENDIF.
        "ADDED BY Rahul Lal CD 8053208 TR  RD2K9A3BNU
        SORT gt_zsce_shortage_gt BY bill_doc_no.

    ELSE. MESSAGE 'No data found for given query'(036) TYPE 'S' DISPLAY
    LIKE 'E'. "#EC NOTEXT

-    LEAVE TO SCREEN sy-dynnr.

-    RETURN.
        CLEAR:gv_flg. gv_flg = 'X'.
        EXIT.

    ENDIF.

    "@ Fetch Accounting document no. based on invoice no. LOOP AT
    gt_zsce_shortage_gt INTO lw_shortage. IF lw_shortage-invoice1 IS NOT
    INITIAL. APPEND lw_shortage-invoice1 TO lt_xblnr. ENDIF.

        IF lw_shortage-invoice2 IS NOT INITIAL.
          APPEND lw_shortage-invoice2 TO lt_xblnr.
        ENDIF.

        IF lw_shortage-fcpl_by_ril IS NOT INITIAL.
          APPEND lw_shortage-fcpl_by_ril TO lt_xblnr.
        ENDIF.
        CLEAR lw_shortage.

    ENDLOOP.

    SORT lt_xblnr BY table_line. DELETE ADJACENT DUPLICATES FROM
    lt_xblnr COMPARING table_line. IF lt_xblnr IS NOT INITIAL. SELECT
    bukrs belnr gjahr xblnr FROM bkpf CLIENT SPECIFIED INTO TABLE
    lt_bkpf FOR ALL ENTRIES IN lt_xblnr WHERE mandt = sy-mandt AND xblnr
    = lt_xblnr-table_line AND blart IN ('RV','DW'). "'AV'. IF sy-subrc
    EQ 0. SORT lt_bkpf BY xblnr. ENDIF. ENDIF. CLEAR:gt_xblnr.
    gt_xblnr\[\] = lt_xblnr\[\]. REFRESH lt_xblnr.

    "@ Fetch incoterm

    CLEAR:gt_tknum,gt_data,gt_tknum_scr. LOOP AT gt_zsce_shortage_gt
    INTO gw_zsce_shortage_gt. gw_tknum = gw_zsce_shortage_gt-tknum.
    APPEND gw_tknum TO gt_tknum.

        gw_tknum_scr-tknum = gw_zsce_shortage_gt-tknum.
        gw_tknum_scr-scrtype = gw_zsce_shortage_gt-scrtype.
        APPEND gw_tknum_scr TO  gt_tknum_scr.
        CLEAR:gw_tknum,gw_zsce_shortage_gt,gw_tknum_scr.

    ENDLOOP.

    CLEAR:gt_bkpf. IF gt_tknum IS NOT INITIAL.
    lcl_road_sr=\>get_crosserver_data( ). ENDIF.

    REFRESH lt_shortage_gt_t.

-   lt_shortage_gt_t = gt_zsce_shortage_gt.

-   SORT lt_shortage_gt_t BY bill_doc_no.

-   DELETE lt_shortage_gt_t WHERE bill_doc_no IS INITIAL.

-   DELETE ADJACENT DUPLICATES FROM lt_shortage_gt_t COMPARING
    bill_doc_no.

-   IF lt_shortage_gt_t IS NOT INITIAL.

-    SELECT vbeln inco1

-      FROM vbrk CLIENT SPECIFIED

-      INTO TABLE lt_vbrk

-      FOR ALL ENTRIES IN lt_shortage_gt_t

-      WHERE mandt = sy-mandt

-      AND vbeln = lt_shortage_gt_t-bill_doc_no.

-    IF sy-subrc EQ 0.

-      SORT lt_vbrk BY vbeln.

-    ENDIF.

-   ENDIF.

-   REFRESH lt_shortage_gt_t.

```{=html}
<!-- -->
```
    IF s_mfgrp IS NOT INITIAL.
      CALL METHOD lcl_road_sr=>filter_qwik_shipment.
    ENDIF.

    IF gt_zsce_shortage_gt IS INITIAL.
      MESSAGE 'No data found for given query'(036) TYPE 'S' DISPLAY LIKE 'E'. "#EC NOTEXT

-    LEAVE TO SCREEN sy-dynnr.

-    RETURN.
        CLEAR:gv_flg. gv_flg = 'X'.
        EXIT.

    ENDIF.

    lt_shortage_gt_t = gt_zsce_shortage_gt. DELETE lt_shortage_gt_t
    WHERE bill_doc_no IS INITIAL. DELETE ADJACENT DUPLICATES FROM
    lt_shortage_gt_t COMPARING bill_doc_no. IF lt_shortage_gt_t IS NOT
    INITIAL. SELECT vbeln spart werks prctr FROM vbrp CLIENT SPECIFIED
    INTO TABLE lt_vbrp FOR ALL ENTRIES IN lt_shortage_gt_t WHERE mandt =
    sy-mandt AND vbeln = lt_shortage_gt_t-bill_doc_no. IF sy-subrc EQ 0.
    SORT lt_vbrp BY vbeln. ENDIF.

    ENDIF. REFRESH lt_shortage_gt_t.

-   lt_shortage_gt_l = gt_zsce_shortage_gt.

-   DELETE lt_shortage_gt_l WHERE vbeln IS INITIAL.

-   DELETE ADJACENT DUPLICATES FROM lt_shortage_gt_l COMPARING vbeln.

-   

-   IF lt_shortage_gt_l\[\] IS NOT INITIAL.

-    SELECT vbeln matnr werks

-      FROM lips CLIENT SPECIFIED

-      INTO TABLE lt_lips

-      FOR ALL ENTRIES IN lt_shortage_gt_l

-      WHERE mandt = sy-mandt

-      AND vbeln = lt_shortage_gt_l-vbeln.

-    IF sy-subrc EQ 0.

-      SORT lt_lips BY vbeln.

-    ENDIF.

-   

-    IF  lt_lips[] IS NOT INITIAL.

-      SELECT matnr spart

-        FROM mara CLIENT SPECIFIED

-        INTO TABLE lt_mara

-        FOR ALL ENTRIES IN lt_lips

-        WHERE mandt =  sy-mandt

-        AND matnr = lt_lips-matnr.

-   

-      IF sy-subrc EQ 0.

-        SORT lt_mara BY matnr.

-      ENDIF.

-    ENDIF.

-   

-    DELETE lt_shortage_gt_l WHERE bill_doc_no IS INITIAL.

-    DELETE ADJACENT DUPLICATES FROM lt_shortage_gt_l COMPARING bill_doc_no.

-   

-    SELECT mblnr prctr

-       FROM mseg CLIENT SPECIFIED

-       INTO TABLE lt_mseg

-       FOR ALL ENTRIES IN lt_shortage_gt_l

-       WHERE  mandt =  sy-mandt

-       AND   mblnr = lt_shortage_gt_l-bill_doc_no.

-   

-   ENDIF.

```{=html}
<!-- -->
```
    "@ Fetch region

-   lt_vbrp_t = lt_vbrp.

-   SORT lt_vbrp_t BY werks.

-   DELETE ADJACENT DUPLICATES FROM lt_vbrp_t COMPARING werks.

-   IF lt_vbrp_t IS NOT INITIAL.

-    SELECT werks regio FROM t001w CLIENT SPECIFIED

-      INTO TABLE lt_regio

-      FOR ALL ENTRIES IN lt_vbrp_t

-      WHERE mandt = sy-mandt

-      AND   werks = lt_vbrp_t-werks.

-    IF sy-subrc EQ 0.

-      SORT lt_regio BY werks.

-    ENDIF.

-   ENDIF.

-   REFRESH lt_vbrp_t.

```{=html}
<!-- -->
```
    "@ Fetch plant

-   LOOP AT lt_regio INTO lw_regio.

-    CONCATENATE: 'RIL' lw_regio-regio INTO lw_region-addrnumber.

-    lw_region-regio = lw_regio-regio.

-    APPEND lw_region TO lt_region.

-    CLEAR lw_region.

-   ENDLOOP.

-   SORT lt_region BY addrnumber.

-   DELETE lt_region WHERE addrnumber IS INITIAL.

-   DELETE ADJACENT DUPLICATES FROM lt_region COMPARING addrnumber.

-   IF lt_region IS NOT INITIAL.

-    SELECT addrnumber date_from nation name1

-      FROM yrtladrc CLIENT SPECIFIED

-      INTO TABLE lt_yrtladrc

-      FOR ALL ENTRIES IN lt_region

-      WHERE client = sy-mandt

-      AND   addrnumber = lt_region-addrnumber.

-    IF sy-subrc EQ 0 .

-      SORT lt_yrtladrc BY addrnumber.

-    ENDIF.

-   ENDIF.

```{=html}
<!-- -->
```
    SORT: lt_regio BY werks,
          lt_region BY regio,
          lt_yrtladrc BY addrnumber.

    LOOP AT gt_zsce_shortage_gt INTO lw_shortage .

      IF p_rsr_i EQ abap_false.          "and LW_SHORTAGE-CHRG_CODE <> 'ZCSD'.

-      READ TABLE lt_vbrk INTO lw_vbrk WITH KEY vbeln = lw_shortage-bill_doc_no BINARY SEARCH.
          READ TABLE gt_data INTO gw_data WITH KEY tknum = lw_shortage-tknum BINARY SEARCH.
          IF sy-subrc EQ 0 AND gw_data-inco1 NE 'FRB'.
            lw_final-incoterm = gw_data-inco1.
            lw_final-spart = gw_data-spart.
            lw_final-prctr = gw_data-prctr.
            lw_final-werks = gw_data-werks.
            lw_final-bukrs = gw_data-bukrs.
          ELSE.
            CLEAR: lw_shortage,lw_final.
            CONTINUE.
          ENDIF.
        ENDIF.

-    IF p_rsr_i EQ abap_true AND lw_shortage-chrg_code <> 'YC07'.***BOC BY p10068208  CD 8046477  TR  RD2K9A30Q3   on 28.08.2020.
        IF p_rsr_i EQ abap_true .                    "condtion of  chrg_code <> 'YC07 has been removed                  "BOC BY p10068208  CD 8046477 TR  RD2K9A30Q3   on 28.08.2020.

-      READ TABLE lt_vbrk INTO lw_vbrk WITH KEY vbeln = lw_shortage-bill_doc_no BINARY SEARCH.
          READ TABLE gt_data INTO gw_data WITH KEY tknum = lw_shortage-tknum BINARY SEARCH.
          IF sy-subrc EQ 0 AND gw_data-inco1 NE 'FRB'.
            lw_final-incoterm = gw_data-inco1.
            lw_final-spart = gw_data-spart.
            lw_final-prctr = gw_data-prctr.
            lw_final-werks = gw_data-werks.     " plant value added for RP2 data                          "BOC BY p10068208  CD 8046477 TR  RD2K9A30Q3   on 28.08.2020.
            lw_final-bukrs = gw_data-bukrs.
          ELSE.
            CLEAR: lw_shortage,lw_final.
            CONTINUE.
          ENDIF.
        ENDIF.

        MOVE-CORRESPONDING lw_shortage TO lw_final.

-    READ TABLE lt_vbrp INTO lw_vbrp WITH KEY vbeln = lw_shortage-bill_doc_no BINARY SEARCH.

-    IF sy-subrc EQ 0.

-      lw_final-spart = lw_vbrp-spart.

-      READ TABLE lt_regio INTO lw_regio WITH KEY werks = lw_vbrp-werks BINARY SEARCH.

-      IF sy-subrc EQ 0.

-        READ TABLE lt_region INTO lw_region WITH KEY regio = lw_regio-regio BINARY SEARCH.

-        IF sy-subrc EQ 0.

-          READ TABLE lt_yrtladrc INTO lw_yrtladrc WITH KEY addrnumber = lw_region-addrnumber

-                                                                    BINARY SEARCH.

-          IF sy-subrc EQ 0.

-            lw_final-werks = lw_yrtladrc-name1.

-          ENDIF.

-        ENDIF.

-      ENDIF.

-      lw_final-prctr = lw_vbrp-prctr.

-    ENDIF.

-    READ TABLE lt_lips INTO lw_lips WITH KEY vbeln = lw_shortage-vbeln BINARY SEARCH.

-    IF sy-subrc EQ 0 AND lw_shortage-scrtype = 'INRO'.

-      lw_final-werks = lw_lips-werks.

-      READ TABLE lt_mara INTO lw_mara WITH KEY matnr =  lw_lips-matnr BINARY SEARCH.

-      IF sy-subrc EQ 0.

-        lw_final-spart = lw_mara-spart.

-      ENDIF.

-    ENDIF.

-    READ TABLE lt_mseg INTO lw_mseg WITH KEY  mblnr = lw_shortage-bill_doc_no BINARY SEARCH.

-    IF sy-subrc = 0 AND lw_shortage-scrtype = 'INRO'.

-      lw_final-prctr = lw_mseg-prctr.

-    ENDIF.

        READ TABLE lt_bkpf INTO lw_bkpf WITH KEY xblnr = lw_shortage-invoice1 BINARY SEARCH.
        IF sy-subrc EQ 0.
          lw_final-account_doc1 = lw_bkpf-belnr.
        ENDIF.

        READ TABLE gt_bkpf INTO gw_bkpf WITH KEY xblnr = lw_shortage-invoice2 BINARY SEARCH.
        IF sy-subrc EQ 0.
          lw_final-account_doc2 = gw_bkpf-belnr.
        ENDIF.

        READ TABLE lt_bkpf INTO gw_bkpf WITH KEY xblnr = lw_shortage-fcpl_by_ril BINARY SEARCH.
        IF sy-subrc EQ 0.
          lw_final-account_doc3 = gw_bkpf-belnr.
        ENDIF.

        APPEND lw_final TO gt_final.
        CLEAR :lw_final,gw_bkpf.

    ENDLOOP.

    SORT gt_final BY spart werks prctr.

    " Build unique reference no = vendor + service Plant + date(month)
    SORT gt_final BY lifnr tknum. REFRESH lt_ref.

    LOOP AT gt_final INTO lw_final WHERE unique_ref_no2 IS INITIAL.
    lw_final_temp = lw_final. AT END OF tknum. "#EC AT_LOOP_WH IF
    lw_final_temp-spart IS INITIAL OR lw_final_temp-werks IS INITIAL OR
    lw_final_temp-prctr IS INITIAL. CONCATENATE: 'Division or Plant or
    Profit center should not be initial for vendor:'(037)"#EC NOTEXT
    lw_final_temp-lifnr INTO lw_ref-remarks SEPARATED BY space.
    lw_ref-indicator = abap_true. ENDIF.

          CALL FUNCTION 'CONVERSION_EXIT_ALPHA_OUTPUT'
            EXPORTING
              input  = lw_final_temp-lifnr
            IMPORTING
              output = lw_lifnr.

          CALL FUNCTION 'CONVERSION_EXIT_ALPHA_OUTPUT'
            EXPORTING
              input  = lw_final_temp-prctr
            IMPORTING
              output = lw_prctr.


          IF  p_petc = abap_true.
            CONCATENATE: lw_lifnr '-' gc_ptc '-'  lw_final_temp-spart '-'                                     "lw_lifnr '-'
                         lw_final_temp-werks '-' lw_prctr '-'
                         lw_final_temp-ro_outdate+4(2) '-' lw_final_temp-ro_outdate+0(4)
                         INTO lw_ref-unq_ref_no.
          ELSEIF p_rnm = abap_true.
            CONCATENATE:lw_lifnr '-' gc_rnm '-'  lw_final_temp-spart '-'                                     "lw_lifnr '-'
                       lw_final_temp-werks '-' lw_prctr '-'
                       lw_final_temp-ro_outdate+4(2) '-' lw_final_temp-ro_outdate+0(4)
                       INTO lw_ref-unq_ref_no.
          ENDIF.
          lw_ref-tknum = lw_final_temp-tknum.

          CLEAR : lt_ref_ip,lt_ref_op.
          APPEND lw_ref TO lt_ref_ip.

          CALL FUNCTION 'Z_SCM_REF_CHECK'
            EXPORTING
              it_ref = lt_ref_ip
            IMPORTING
              et_ref = lt_ref_op.
          READ TABLE lt_ref_op INTO lw_ref_op INDEX 1.
          IF sy-subrc = 0.
            lw_ref-unq_ref_no = lw_ref_op-unq_ref_no.
          ENDIF.

          APPEND lw_ref TO lt_ref.
          CLEAR lw_ref.
        ENDAT.
        CLEAR: lw_final_temp,lw_final,lw_lifnr,lw_prctr.

    ENDLOOP.

    IF gt_final IS NOT INITIAL.

        SELECT lifnr name1 FROM lfa1
            INTO TABLE lt_lfa1 FOR
           ALL ENTRIES IN  gt_final
           WHERE lifnr = gt_final-lifnr.
        IF sy-subrc = 0.
          SORT lt_lfa1 BY lifnr.
        ENDIF.

        CLEAR:gt_final_temp.
        gt_final_temp = gt_final.
        SORT gt_final_temp BY chrg_code.
        DELETE gt_final_temp WHERE chrg_code IS INITIAL.
        DELETE ADJACENT DUPLICATES FROM gt_final_temp COMPARING chrg_code.

        IF  gt_final_temp  IS NOT INITIAL.

          SELECT spras
                 kvewe
                 kappl
                 kschl
                 vtext
                 FROM t685t
                 INTO TABLE gt_t685t
                 FOR ALL ENTRIES IN gt_final_temp
                 WHERE  spras = sy-langu
                 AND  kvewe = 'A'
                 AND  kappl = 'F'
                 AND  kschl = gt_final_temp-chrg_code.
          IF sy-subrc = 0.
            SORT  gt_t685t BY  kschl.
          ENDIF.

          SELECT  name
                  numb
                  kschl
                  remarks
                  FROM zlog_stlmntvr
                  INTO TABLE gt_cond_desc
                  WHERE name = 'ZSCE_LD_CONDITIONS_DESC'
                  AND   active = abap_true.
          IF sy-subrc = 0.
            SORT gt_cond_desc BY kschl.
          ENDIF.

        ENDIF.


        LOOP AT gt_final ASSIGNING <lfs_final>.
          READ TABLE lt_lfa1 INTO lw_lfa1 WITH KEY lifnr = <lfs_final>-lifnr BINARY SEARCH.
          IF sy-subrc = 0.
            <lfs_final>-name1 = lw_lfa1-name1.
          ENDIF.
          READ TABLE gt_t685t INTO gw_t685t WITH KEY kschl = <lfs_final>-chrg_code BINARY SEARCH.
          IF sy-subrc = 0.
            <lfs_final>-vtext = gw_t685t-vtext.
          ELSE.
            READ TABLE gt_cond_desc INTO gw_cond_desc WITH KEY kschl = <lfs_final>-chrg_code BINARY SEARCH.
            IF sy-subrc = 0.
              <lfs_final>-vtext = gw_cond_desc-remarks.
            ENDIF.
          ENDIF.

-      ELSEIF <lfs_final>-chrg_code = 'YGAS'.

-        <lfs_final>-vtext = 'Gas Shrtg Recovery'(078).

    \*\*\* added by Rahul Lal CD CD 8053208

-      ELSEIF <lfs_final>-chrg_code = 'YRAR'.

-        <lfs_final>-vtext = 'RARFS Recovery'(082).

-      ELSEIF <lfs_final>-chrg_code = 'YUNB'.

-        <lfs_final>-vtext = 'Unbill Shrtg Recovery'(083).

    \*\*\* added by Rahul Lal CD CD 8053208

-      ENDIF.
          CLEAR:lw_final.
        ENDLOOP.

    ENDIF.

    SORT lt_ref BY tknum indicator.

    IF lt_ref IS NOT INITIAL. LOOP AT gt_final ASSIGNING
    `<lfs_final>`{=html} WHERE unique_ref_no2 IS INITIAL. READ TABLE
    lt_ref INTO lw_ref WITH KEY tknum = `<lfs_final>`{=html}-tknum
    indicator = abap_false. IF sy-subrc EQ 0.
    `<lfs_final>`{=html}-unique_ref_no2 = lw_ref-unq_ref_no.

            UPDATE zsce_shortage_gt SET unique_ref_no2 = <lfs_final>-unique_ref_no2
                                                   WHERE lifnr = <lfs_final>-lifnr
                                                   AND   tknum = <lfs_final>-tknum
                                                   AND   vbeln = <lfs_final>-vbeln
                                                   AND   bill_doc_no = <lfs_final>-bill_doc_no
                                                   AND   chrg_code = <lfs_final>-chrg_code.
            IF sy-subrc EQ 0.
              lw_flag = abap_true.
            ENDIF.
          ENDIF.
        ENDLOOP.

    ENDIF.

    IF lw_flag EQ abap_true. COMMIT WORK. CLEAR lw_flag. ELSE. ROLLBACK
    WORK. ENDIF.

    SORT gt_final BY lifnr unique_ref_no2.

    REFRESH : lt_regio, lt_region, lt_yrtladrc,lt_bkpf.

    IF gt_final\[\] IS INITIAL. MESSAGE 'No data found'(022) TYPE 'S'
    DISPLAY LIKE 'E'. CLEAR:gv_flg. gv_flg = 'X'. EXIT. ENDIF.

    ENDMETHOD. "road_sales_inv_fetch_qwik_data

    METHOD arrange_fields. FIELD-SYMBOLS:`<lfs_fcat>`{=html} LIKE LINE
    OF gt_fcatlog. CONSTANTS : lc_app_cust_amt TYPE lvc_fname VALUE
    'APP_CUST_AMT', lc_dms_no TYPE lvc_fname VALUE 'DMS_NO'.

    IF p_fril EQ abap_true.

        LOOP AT gt_fcatlog ASSIGNING <lfs_fcat>.
          IF <lfs_fcat>-fieldname EQ 'LIFNR'.
            <lfs_fcat>-col_pos = '1'.
          ENDIF.

          IF <lfs_fcat>-fieldname EQ 'NAME1'.
            <lfs_fcat>-col_pos =   '2'.
            <lfs_fcat>-coltext =   'Vendor name'(069).
            <lfs_fcat>-scrtext_l = 'Vendor name'(069).
            <lfs_fcat>-scrtext_m = 'Vendor name'(069).
            <lfs_fcat>-scrtext_s = 'Vendor name'(069).
          ENDIF.


          IF <lfs_fcat>-fieldname EQ 'SPART'.
            <lfs_fcat>-col_pos = '3'.
          ENDIF.

          IF <lfs_fcat>-fieldname EQ 'WERKS'.
            <lfs_fcat>-col_pos = '4'.
            <lfs_fcat>-outputlen = '6'.
          ENDIF.

          IF <lfs_fcat>-fieldname EQ 'PRCTR'.
            <lfs_fcat>-outputlen = '12'.
            <lfs_fcat>-col_pos = '5'.
          ENDIF.

          IF <lfs_fcat>-fieldname EQ 'TKNUM'.
            <lfs_fcat>-col_pos = '6'.
          ENDIF.

          IF <lfs_fcat>-fieldname EQ 'VBELN'.
            <lfs_fcat>-col_pos = '7'.
          ENDIF.


          IF <lfs_fcat>-fieldname EQ 'BILL_DOC_NO'.

            <lfs_fcat>-col_pos = '8'.

            <lfs_fcat>-coltext = 'DCPI Number'(016).
            <lfs_fcat>-scrtext_l = 'DCPI Number'(016).
            <lfs_fcat>-scrtext_m = 'DCPI Number'(016).
            <lfs_fcat>-scrtext_s = 'DCPI Number'(016).

          ENDIF.

          IF <lfs_fcat>-fieldname EQ 'INCOTERM'.
            <lfs_fcat>-outputlen = 8.
            <lfs_fcat>-col_pos = '9'.
          ENDIF.

          IF <lfs_fcat>-fieldname EQ 'MFRGR'.

-        <LFS_FCAT>-OUTPUTLEN = 8.
            <lfs_fcat>-col_pos = '10'.
          ENDIF.


          IF <lfs_fcat>-fieldname EQ 'RO_OUTDATE'.
            <lfs_fcat>-col_pos = '11'.
          ENDIF.

          IF <lfs_fcat>-fieldname EQ 'CUST_CREDIT_AMT'.
            <lfs_fcat>-col_pos = '12'.
          ENDIF.

          IF <lfs_fcat>-fieldname EQ 'UNIQUE_REF_NO2'.
            <lfs_fcat>-outputlen = '35'.
            <lfs_fcat>-col_pos = '13'.
          ENDIF.


          IF <lfs_fcat>-fieldname EQ 'INVOICE1'.
            <lfs_fcat>-col_pos = '14'.
          ENDIF.

          IF <lfs_fcat>-fieldname EQ 'ACCOUNT_DOC1'.
            <lfs_fcat>-col_pos = '15'.
          ENDIF.

          IF <lfs_fcat>-fieldname EQ 'INVOICE2'.
            <lfs_fcat>-col_pos = '16'.
          ENDIF.

          IF <lfs_fcat>-fieldname EQ 'ACCOUNT_DOC2'.
            <lfs_fcat>-col_pos = '17'.
          ENDIF.


          IF <lfs_fcat>-fieldname EQ 'FCPL_BY_RIL'.
            <lfs_fcat>-col_pos = '18'.
          ENDIF.

          IF <lfs_fcat>-fieldname EQ 'ACCOUNT_DOC3'.
            <lfs_fcat>-col_pos = '19'.
          ENDIF.

          IF <lfs_fcat>-fieldname EQ 'FI_DOC2'.
            <lfs_fcat>-col_pos = '20'.
          ENDIF.


          IF <lfs_fcat>-fieldname EQ 'REMARKS'.
            <lfs_fcat>-col_pos = '21'.
          ENDIF.

          IF <lfs_fcat>-fieldname EQ 'IRN_STAT_FLAG'.
            <lfs_fcat>-coltext = 'IRN Stat Flag '(074).
            <lfs_fcat>-scrtext_l = 'IRN Stat Flag'(074).
            <lfs_fcat>-scrtext_m = 'IRN Stat Flag'(074).
            <lfs_fcat>-scrtext_s = 'IRN Stat Flag'(074).
            <lfs_fcat>-outputlen = 1.
            <lfs_fcat>-col_pos = '22'.
          ENDIF.

          IF <lfs_fcat>-fieldname EQ 'IRN_MSG'.
            <lfs_fcat>-coltext = 'IRN Msg '(075).
            <lfs_fcat>-scrtext_l = 'IRN Msg'(075).
            <lfs_fcat>-scrtext_m = 'IRN Msg '(075).
            <lfs_fcat>-scrtext_s = 'IRN Msg '(075).
            <lfs_fcat>-outputlen = 70.
            <lfs_fcat>-col_pos = '23'.
          ENDIF.

          IF <lfs_fcat>-fieldname EQ 'BUKRS'.
            <lfs_fcat>-col_pos = '24'.
          ENDIF.

        ENDLOOP.

    ELSEIF p_fcust EQ abap_true."p_rcust EQ abap_true OR p_fcust EQ
    abap_true.

        LOOP AT gt_fcatlog ASSIGNING <lfs_fcat>.
          IF <lfs_fcat>-fieldname EQ 'LIFNR'.
            <lfs_fcat>-col_pos = '1'.
          ENDIF.

          IF <lfs_fcat>-fieldname EQ 'TKNUM'.
            <lfs_fcat>-col_pos = '2'.
          ENDIF.

          IF <lfs_fcat>-fieldname EQ 'VBELN'.
            <lfs_fcat>-col_pos = '3'.
          ENDIF.


          IF <lfs_fcat>-fieldname EQ 'SPART'.
            <lfs_fcat>-col_pos = '4'.
            <lfs_fcat>-outputlen = '10'.
          ENDIF.
          IF <lfs_fcat>-fieldname EQ 'VTWEG'.
            <lfs_fcat>-col_pos = '5'.
            <lfs_fcat>-outputlen = '10'.
          ENDIF.

          IF <lfs_fcat>-fieldname EQ 'BILL_DOC_NO'.
            <lfs_fcat>-col_pos = '6'.

            <lfs_fcat>-coltext = 'DCPI Number'(016).
            <lfs_fcat>-scrtext_l = 'DCPI Number'(016).
            <lfs_fcat>-scrtext_m = 'DCPI Number'(016).
            <lfs_fcat>-scrtext_s = 'DCPI Number'(016).
          ENDIF.


          IF <lfs_fcat>-fieldname EQ 'KUNRG'.
            <lfs_fcat>-outputlen = 10.
            <lfs_fcat>-col_pos = '7'.
          ENDIF.

          IF <lfs_fcat>-fieldname EQ 'NAME1'.
            <lfs_fcat>-coltext = 'Customer Name'(017).
            <lfs_fcat>-scrtext_l = 'Customer Name'(017).
            <lfs_fcat>-scrtext_m = 'Customer Name'(017).
            <lfs_fcat>-scrtext_s = 'Customer Name'(017).
            <lfs_fcat>-outputlen = 35.
            <lfs_fcat>-col_pos = '8'.
          ENDIF.

          IF <lfs_fcat>-fieldname EQ 'INCOTERM'.
            <lfs_fcat>-outputlen = 8.
            <lfs_fcat>-col_pos = '9'.
          ENDIF.

          IF <lfs_fcat>-fieldname EQ 'MFRGR'.

-        <LFS_FCAT>-OUTPUTLEN = 8.
            <lfs_fcat>-col_pos = '10'.
          ENDIF.

          IF <lfs_fcat>-fieldname EQ 'RO_OUTDATE'.
            <lfs_fcat>-col_pos = '11'.
          ENDIF.


          IF <lfs_fcat>-fieldname EQ 'CUST_CREDIT_AMT'.
            <lfs_fcat>-col_pos = '12'.
          ENDIF.

          IF <lfs_fcat>-fieldname EQ 'GST_INV_NO'.
            <lfs_fcat>-col_pos = '13'.
            <lfs_fcat>-edit    = 'X'.
          ENDIF.

          IF <lfs_fcat>-fieldname EQ 'INVOICE_DT'.
            <lfs_fcat>-col_pos = '14'.
            <lfs_fcat>-edit    = 'X'.
          ENDIF.

          IF <lfs_fcat>-fieldname EQ 'INVOICE_AMT'.
            <lfs_fcat>-col_pos = '15'.
            <lfs_fcat>-edit    = 'X'.
          ENDIF.

          IF <lfs_fcat>-fieldname EQ lc_dms_no.
            <lfs_fcat>-col_pos = '16'.
            <lfs_fcat>-coltext = 'DMS Number'(018).
            <lfs_fcat>-scrtext_l = 'DMS Number'(018).
            <lfs_fcat>-scrtext_m = 'DMS Number'(018).
            <lfs_fcat>-scrtext_s = 'DMS Number'(018).
            <lfs_fcat>-hotspot = abap_true.
            <lfs_fcat>-no_zero = abap_true.
          ENDIF.


          IF <lfs_fcat>-fieldname EQ 'INVOICE1'.
            <lfs_fcat>-col_pos = '17'.
          ENDIF.

          IF <lfs_fcat>-fieldname EQ 'ACCOUNT_DOC1'.
            <lfs_fcat>-col_pos = '18'.
          ENDIF.


          IF <lfs_fcat>-fieldname EQ 'INVOICE2'.
            <lfs_fcat>-col_pos = '19'.
          ENDIF.

          IF <lfs_fcat>-fieldname EQ 'ACCOUNT_DOC2'.
            <lfs_fcat>-col_pos = '20'.
          ENDIF.

          IF <lfs_fcat>-fieldname EQ 'FCPL_BY_RIL'.
            <lfs_fcat>-col_pos = '21'.
          ENDIF.

          IF <lfs_fcat>-fieldname EQ 'ACCOUNT_DOC3'.
            <lfs_fcat>-col_pos = '22'.
          ENDIF.

          IF <lfs_fcat>-fieldname EQ 'INVOICE3'.
            <lfs_fcat>-col_pos = '23'.
          ENDIF.
          IF <lfs_fcat>-fieldname EQ 'ACCOUNT_DOC4'.
            <lfs_fcat>-col_pos = '24'.
          ENDIF.

          IF <lfs_fcat>-fieldname EQ 'REMARKS'.
            <lfs_fcat>-col_pos = '25'.
          ENDIF.

          IF <lfs_fcat>-fieldname EQ 'IRN_STAT_FLAG'.
            <lfs_fcat>-coltext = 'IRN Stat Flag '(074).
            <lfs_fcat>-scrtext_l = 'IRN Stat Flag'(074).
            <lfs_fcat>-scrtext_m = 'IRN Stat Flag'(074).
            <lfs_fcat>-scrtext_s = 'IRN Stat Flag'(074).
            <lfs_fcat>-outputlen = 1.
            <lfs_fcat>-col_pos = '26'.
          ENDIF.

          IF <lfs_fcat>-fieldname EQ 'IRN_MSG'.
            <lfs_fcat>-coltext = 'IRN Msg '(075).
            <lfs_fcat>-scrtext_l = 'IRN Msg'(075).
            <lfs_fcat>-scrtext_m = 'IRN Msg '(075).
            <lfs_fcat>-scrtext_s = 'IRN Msg '(075).
            <lfs_fcat>-outputlen = 70.
            <lfs_fcat>-col_pos = '27'.
          ENDIF.
        ENDLOOP.

    ELSEIF p_rcust EQ abap_true. LOOP AT gt_fcatlog ASSIGNING
    `<lfs_fcat>`{=html}. IF `<lfs_fcat>`{=html}-fieldname EQ 'LIFNR'.
    `<lfs_fcat>`{=html}-col_pos = '1'. ENDIF.

          IF <lfs_fcat>-fieldname EQ 'TKNUM'.
            <lfs_fcat>-col_pos = '2'.
          ENDIF.

          IF <lfs_fcat>-fieldname EQ 'VBELN'.
            <lfs_fcat>-col_pos = '3'.
          ENDIF.

          IF <lfs_fcat>-fieldname EQ 'SPART'.
            <lfs_fcat>-col_pos = '4'.
            <lfs_fcat>-outputlen = '10'.
          ENDIF.
          IF <lfs_fcat>-fieldname EQ 'VTWEG'.
            <lfs_fcat>-col_pos = '5'.
            <lfs_fcat>-outputlen = '10'.
          ENDIF.
          IF <lfs_fcat>-fieldname EQ 'BILL_DOC_NO'.
            <lfs_fcat>-col_pos = '6'.
            <lfs_fcat>-coltext = 'DCPI Number'(016).
            <lfs_fcat>-scrtext_l = 'DCPI Number'(016).
            <lfs_fcat>-scrtext_m = 'DCPI Number'(016).
            <lfs_fcat>-scrtext_s = 'DCPI Number'(016).
          ENDIF.

          IF <lfs_fcat>-fieldname EQ 'KUNRG'.
            <lfs_fcat>-outputlen = 10.
            <lfs_fcat>-col_pos = '7'.
          ENDIF.

          IF <lfs_fcat>-fieldname EQ 'NAME1'.
            <lfs_fcat>-coltext = 'Customer Name'(017).
            <lfs_fcat>-scrtext_l = 'Customer Name'(017).
            <lfs_fcat>-scrtext_m = 'Customer Name'(017).
            <lfs_fcat>-scrtext_s = 'Customer Name'(017).
            <lfs_fcat>-outputlen = 35.
            <lfs_fcat>-col_pos = '8'.
          ENDIF.


          IF <lfs_fcat>-fieldname EQ 'INCOTERM'.
            <lfs_fcat>-outputlen = 8.
            <lfs_fcat>-col_pos = '9'.
          ENDIF.

          IF <lfs_fcat>-fieldname EQ 'MFRGR'.

-        <LFS_FCAT>-OUTPUTLEN = 8.
            <lfs_fcat>-col_pos = '10'.
          ENDIF.

          IF <lfs_fcat>-fieldname EQ 'RECOVERY_CURR'.

-        <LFS_FCAT>-OUTPUTLEN = 8.
            <lfs_fcat>-col_pos = '11'.
          ENDIF.


          IF <lfs_fcat>-fieldname EQ 'RO_OUTDATE'.
            <lfs_fcat>-col_pos = '12'.
          ENDIF.


          IF <lfs_fcat>-fieldname EQ 'CUST_CREDIT_AMT'.
            <lfs_fcat>-col_pos = '13'.
          ENDIF.

          IF <lfs_fcat>-fieldname EQ lc_app_cust_amt.
            <lfs_fcat>-col_pos = '14'.
            <lfs_fcat>-edit      = abap_true.
          ENDIF.

          IF <lfs_fcat>-fieldname EQ 'INVOICE1'.
            <lfs_fcat>-col_pos = '15'.
          ENDIF.

          IF <lfs_fcat>-fieldname EQ 'ACCOUNT_DOC1'.
            <lfs_fcat>-col_pos = '16'.
          ENDIF.

          IF <lfs_fcat>-fieldname EQ 'INVOICE2'.
            <lfs_fcat>-col_pos = '17'.
          ENDIF.

          IF <lfs_fcat>-fieldname EQ 'ACCOUNT_DOC2'.
            <lfs_fcat>-col_pos = '18'.
          ENDIF.

          IF <lfs_fcat>-fieldname EQ 'FCPL_BY_RIL'.
            <lfs_fcat>-col_pos = '19'.
          ENDIF.

          IF <lfs_fcat>-fieldname EQ 'ACCOUNT_DOC3'.
            <lfs_fcat>-col_pos = '20'.
          ENDIF.

          IF <lfs_fcat>-fieldname EQ 'INVOICE3'.
            <lfs_fcat>-col_pos = '21'.
          ENDIF.
          IF <lfs_fcat>-fieldname EQ 'ACCOUNT_DOC4'.
            <lfs_fcat>-col_pos = '22'.
          ENDIF.

          IF <lfs_fcat>-fieldname EQ 'REMARKS'.
            <lfs_fcat>-col_pos = '23'.
          ENDIF.
          IF <lfs_fcat>-fieldname EQ 'REMARKS'.
            <lfs_fcat>-col_pos = '24'.
            <lfs_fcat>-no_out   = abap_true.
          ENDIF.

          IF <lfs_fcat>-fieldname EQ 'IRN_STAT_FLAG'.
            <lfs_fcat>-coltext = 'IRN Stat Flag '(074).
            <lfs_fcat>-scrtext_l = 'IRN Stat Flag'(074).
            <lfs_fcat>-scrtext_m = 'IRN Stat Flag'(074).
            <lfs_fcat>-scrtext_s = 'IRN Stat Flag'(074).
            <lfs_fcat>-outputlen = 1.
            <lfs_fcat>-col_pos = '25'.
          ENDIF.

          IF <lfs_fcat>-fieldname EQ 'IRN_MSG'.
            <lfs_fcat>-coltext = 'IRN Msg '(075).
            <lfs_fcat>-scrtext_l = 'IRN Msg'(075).
            <lfs_fcat>-scrtext_m = 'IRN Msg '(075).
            <lfs_fcat>-scrtext_s = 'IRN Msg '(075).
            <lfs_fcat>-outputlen = 70.
            <lfs_fcat>-col_pos = '26'.
          ENDIF.

        ENDLOOP.

    ELSE. LOOP AT gt_fcatlog ASSIGNING `<lfs_fcat>`{=html}. IF
    `<lfs_fcat>`{=html}-fieldname EQ 'LIFNR'.
    `<lfs_fcat>`{=html}-col_pos = '1'. ENDIF.

          IF <lfs_fcat>-fieldname EQ 'NAME1'.
            <lfs_fcat>-col_pos = '2'.
            <lfs_fcat>-coltext =   'Vendor name'(069).
            <lfs_fcat>-scrtext_l = 'Vendor name'(069).
            <lfs_fcat>-scrtext_m = 'Vendor name'(069).
            <lfs_fcat>-scrtext_s = 'Vendor name'(069).
          ENDIF.



          IF <lfs_fcat>-fieldname EQ 'TKNUM'.
            <lfs_fcat>-col_pos = '3'.
          ENDIF.

          IF <lfs_fcat>-fieldname EQ 'VBELN'.
            <lfs_fcat>-col_pos = '4'.
          ENDIF.
          IF <lfs_fcat>-fieldname EQ 'BILL_DOC_NO'.
            <lfs_fcat>-col_pos = '5'.
            <lfs_fcat>-coltext = 'DCPI Number'(016).
            <lfs_fcat>-scrtext_l = 'DCPI Number'(016).
            <lfs_fcat>-scrtext_m = 'DCPI Number'(016).
            <lfs_fcat>-scrtext_s = 'DCPI Number'(016).

          ENDIF.

          IF <lfs_fcat>-fieldname EQ 'INCOTERM'.
            <lfs_fcat>-outputlen = 8.
            <lfs_fcat>-col_pos = '6'.
          ENDIF.

          IF <lfs_fcat>-fieldname EQ 'MFRGR'.

-        <LFS_FCAT>-OUTPUTLEN = 8.
            <lfs_fcat>-col_pos = '7'.
          ENDIF.

          IF <lfs_fcat>-fieldname EQ 'CHRG_CODE'.

-        <LFS_FCAT>-OUTPUTLEN = 8.
            <lfs_fcat>-col_pos = '8'.
          ENDIF.

          IF <lfs_fcat>-fieldname EQ 'SHORTAGE_QTY'.
            <lfs_fcat>-col_pos = '9'.
            <lfs_fcat>-coltext = 'LD Quantity'(042).          "#EC NOTEXT
            <lfs_fcat>-scrtext_l ='LD Quantity'(042).         "#EC NOTEXT
            <lfs_fcat>-scrtext_m = 'LD Quantity'(042).        "#EC NOTEXT
            <lfs_fcat>-scrtext_s ='LD Quantity'(042).         "#EC NOTEXT
            <lfs_fcat>-outputlen = 12.

-        <LFS_FCAT>-colddictxt = 'L'.

-        SHIFT <LFS_FCAT>-SCRTEXT_M LEFT  DELETING LEADING SPACE.

-        SHIFT <LFS_FCAT>-SCRTEXT_S LEFT  DELETING LEADING SPACE.
          ENDIF.

          IF <lfs_fcat>-fieldname EQ 'SHORTAGE_UOM'.
            <lfs_fcat>-col_pos = '10'.
          ENDIF.

          IF <lfs_fcat>-fieldname EQ 'DELAY_DY'.
            <lfs_fcat>-col_pos = '11'.
          ENDIF.
          IF <lfs_fcat>-fieldname EQ 'RECOVERY_VAL'.
            <lfs_fcat>-col_pos = '12'.
          ENDIF.

          IF <lfs_fcat>-fieldname EQ 'RECOVERY_CURR'.
            <lfs_fcat>-col_pos = '13'.
          ENDIF.

          IF <lfs_fcat>-fieldname EQ 'ZZSERV_PLANT'.
            <lfs_fcat>-col_pos = '14'.
          ENDIF.

          IF <lfs_fcat>-fieldname EQ 'INVOICE1'.
            <lfs_fcat>-col_pos = '15'.
          ENDIF.

          IF <lfs_fcat>-fieldname EQ 'ACCOUNT_DOC1'.
            <lfs_fcat>-col_pos = '16'.
          ENDIF.

          IF <lfs_fcat>-fieldname EQ 'FI_DOC1'.
            <lfs_fcat>-col_pos = '17'.
          ENDIF.

          IF <lfs_fcat>-fieldname EQ 'UNIQUE_REF_NO'.
            <lfs_fcat>-col_pos = '18'.
          ENDIF.

          IF <lfs_fcat>-fieldname EQ 'REMARKS'.
            <lfs_fcat>-col_pos = '19'.
          ENDIF.

          IF <lfs_fcat>-fieldname EQ 'IRN_STAT_FLAG'.
            <lfs_fcat>-coltext = 'IRN Stat Flag '(074).
            <lfs_fcat>-scrtext_l = 'IRN Stat Flag'(074).
            <lfs_fcat>-scrtext_m = 'IRN Stat Flag'(074).
            <lfs_fcat>-scrtext_s = 'IRN Stat Flag'(074).
            <lfs_fcat>-outputlen = 1.
            <lfs_fcat>-col_pos = '20'.
          ENDIF.

          IF <lfs_fcat>-fieldname EQ 'IRN_MSG'.
            <lfs_fcat>-coltext = 'IRN Msg '(075).
            <lfs_fcat>-scrtext_l = 'IRN Msg'(075).
            <lfs_fcat>-scrtext_m = 'IRN Msg '(075).
            <lfs_fcat>-scrtext_s = 'IRN Msg '(075).
            <lfs_fcat>-outputlen = 70.
            <lfs_fcat>-col_pos = '21'.
          ENDIF.

        ENDLOOP.

    ENDIF. ENDMETHOD. "arrange_feilds

    METHOD create_invoice_ril_fcpl.

    TYPES: BEGIN OF lty_fcpl_ril, lifnr TYPE lifnr, uniq TYPE
    zunq_ref_no2, END OF lty_fcpl_ril,

             BEGIN OF lty_log_error,
             unq_ref_no TYPE zunq_ref_no,
             invoice TYPE zinvoice1,
             status TYPE string,
             END OF lty_log_error,

             BEGIN OF lty_shrt_cust,
             lifnr TYPE lifnr,
             bukrs TYPE bukrs,
             vkorg TYPE vkorg,
             vtweg TYPE vtweg,
             spart TYPE spart,
             regio TYPE   regio,
             ship_to_party TYPE kunwe,
             sold_to_party TYPE kunag,
             bill_to_party TYPE kunre,
             payer TYPE kunrg,
             END OF lty_shrt_cust,

             BEGIN OF lty_yrtladrc,
             addrnumber TYPE zaddrnumber,
             date_from TYPE ad_date_fr,
             nation TYPE ad_nation,
             name1 TYPE zad_name1_75,
             END OF lty_yrtladrc,

             BEGIN OF lty_werk_prctr,
             werks TYPE werks_d,
             prctr TYPE prctr,
             addrnumber TYPE zaddrnumber,
             END OF lty_werk_prctr,

             BEGIN OF lty_bkpf,
             bukrs TYPE bukrs,
             belnr TYPE belnr_d,
             gjahr TYPE gjahr,
             xblnr TYPE xblnr1,
             END OF lty_bkpf,

             BEGIN OF lty_t001w,
              werks TYPE t001w-werks,
              regio TYPE t001w-regio,
             END OF lty_t001w,

             BEGIN OF lty_zlog_stlmntvr,
              name TYPE zlog_stlmntvr-name,
              active TYPE zlog_stlmntvr-active,
              remarks TYPE zlog_stlmntvr-remarks,
              matnr TYPE zlog_stlmntvr-matnr,
            END OF lty_zlog_stlmntvr,
            BEGIN OF lty_vbrk1,
            invoice2 TYPE zinvoice2,
            fkdat    TYPE sydatum,
            bukrs    TYPE bukrs, " eswara
            END OF lty_vbrk1,

            BEGIN OF lty_purch_ord,
            purch_ord  TYPE  bstkd,
            END OF lty_purch_ord,

           BEGIN OF lty_val_doc,
           vbeln TYPE vbeln_vf,
           fkart TYPE fkart,
           bstnk_vf   TYPE bstkd,
           fksto  TYPE fksto,
           END OF lty_val_doc,

           BEGIN OF lty_werk_bukrs,
             bukrs TYPE bukrs,
             regio TYPE t001w-regio,
             addrnumber TYPE zaddrnumber,
           END OF lty_werk_bukrs.

    DATA: "lt_final_selected TYPE TABLE OF lty_final, lt_final_update
    TYPE TABLE OF lty_final,

-        lt_shortage_temp   TYPE TABLE OF lty_final,
            lt_selected_row    TYPE TABLE OF lvc_s_row,
            lt_final_temp      TYPE TABLE OF lty_final,
            lt_final_temp1     TYPE TABLE OF lty_final,
            lw_final_temp1     TYPE          lty_final,

-        lt_final_t         TYPE TABLE OF lty_final,
            lt_bkpf            TYPE TABLE OF lty_bkpf,
            lw_bkpf            TYPE          lty_bkpf,
            lt_fril            TYPE TABLE OF lty_fcpl_ril,
            lt_billingdatain   TYPE STANDARD TABLE OF bapivbrk,
            lt_return          TYPE TABLE OF bapiret1,
            lt_success         TYPE TABLE OF bapivbrksuccess,
            lt_log_error       TYPE TABLE OF lty_log_error,
            lt_conditiondatain TYPE STANDARD TABLE OF bapikomv,

-        lt_rowid           TYPE TABLE OF lvc_s_roid,
            lt_shrt_cust       TYPE TABLE OF lty_shrt_cust,
            lt_werk_prft       TYPE TABLE OF lty_werk_prctr,
            lw_werk_prft       TYPE          lty_werk_prctr,
            lt_werk_bukrs      TYPE TABLE OF lty_werk_bukrs,
            lw_werk_bukrs      TYPE          lty_werk_bukrs,
            lt_yrtladrc        TYPE TABLE OF lty_yrtladrc,
            lw_yrtladrc        TYPE          lty_yrtladrc,
            lt_yrtladrc1       TYPE TABLE OF lty_yrtladrc,
            lw_yrtladrc1       TYPE          lty_yrtladrc,
            lw_final           TYPE          lty_final,
            lw_final1          TYPE          lty_final,
            lw_final2          TYPE          lty_final,
            lw_fril            TYPE          lty_fcpl_ril,
            lw_tabix           TYPE          sy-tabix,
            lw_total           TYPE          zcust_cred_amt,
            lw_return          TYPE          bapiret1,
            lt_xblnr           TYPE TABLE OF xblnr1,

-        lw_invoice         TYPE          zinvoice1,
            lw_success         TYPE          bapivbrksuccess,
            lw_creatordatain   TYPE          bapicreatordata,
            lw_testrun         TYPE          bapivbrktestrun-testrun,
            lw_log_error       TYPE          lty_log_error,
            lw_conditiondatain TYPE          bapikomv,
            lw_billingdatain   TYPE          bapivbrk,
            lw_flag            TYPE          char1,
            lw_selected        TYPE          lvc_s_row,

-        lw_shortage        TYPE          zsce_shortage_gt,
            lw_shrt_cust       TYPE          lty_shrt_cust,

-        lw_lifnr           TYPE          lifnr,
            lw_prctr           TYPE          prctr,
            lw_bukrs           TYPE          bukrs,
            lt_t001w           TYPE TABLE OF lty_t001w,
            lw_t001w           TYPE          lty_t001w,
            lw_vkorg           TYPE          vkorg,
            lw_doctype         TYPE          auart,
            lw_billtype        TYPE          fkara,
            lt_final_temp2     TYPE TABLE OF lty_final,
            lw_zlog_stlmntvr   TYPE          lty_zlog_stlmntvr,
            lt_vbrk1           TYPE TABLE OF lty_vbrk1,
            lw_vbrk1           TYPE lty_vbrk1,
            lw_dest            TYPE char70,
            lt_inv2 TYPE  STANDARD TABLE OF zscme_inv2_s,
            lw_inv2 TYPE                    zscme_inv2_s,
            lw_ord  TYPE                    bstkd,
            lt_purch_ord TYPE STANDARD TABLE OF lty_purch_ord,
            lw_purch_ord TYPE                   lty_purch_ord,
            lt_val_doc TYPE STANDARD TABLE OF lty_val_doc,
            lw_val_doc TYPE                   lty_val_doc,
            lt_final_temp3     TYPE TABLE OF lty_final,
            lw_active TYPE zlog_stlmntvr-active.

-        lw_msg             TYPE          string.

    CONSTANTS: lc_1010 TYPE vkorg VALUE '1010', lc_10 TYPE vtweg VALUE
    '10', lc_61 TYPE spart VALUE '61', lc_doctype TYPE auart VALUE
    'YSOR', lc_orbilltype TYPE fkara VALUE 'YSF2', lc_name TYPE
    rvari_vnam VALUE 'ZSCE_LDSHORT_MATNR', lc_name1 TYPE rvari_vnam
    VALUE 'ZSCE_LD_RBML_ACTIVE', lc_qwik_name TYPE rvari_vnam VALUE
    'ZSCM_QWIK_CROSSSERVEER_LD_RFC'.

    FIELD-SYMBOLS:`<lfs_final>`{=html} TYPE lty_final,

-                <lfs_final1> TYPE lty_final,
                    <lfs_final_temp> TYPE lty_final.

-                <lfs_shortage> TYPE zsce_shortage_gt.

    CLEAR lw_zlog_stlmntvr. SELECT name active remarks matnr FROM
    zlog_stlmntvr CLIENT SPECIFIED UP TO 1 ROWS INTO lw_zlog_stlmntvr
    WHERE mandt = sy-mandt AND name = lc_name AND active = abap_true.
    ENDSELECT.

    CLEAR lw_vkorg.

    IF lcl_road_sr=\>gw_flag EQ abap_true. lw_bukrs = 'FCPL'. lw_vkorg =
    '1200'. lw_doctype = 'YCRE'. lw_billtype = 'Z507'. gw_inco2 = 'T01'.
    ELSE. lw_bukrs = 'RIL'. lw_vkorg = '1010'. lw_doctype = 'YSOR'.
    lw_billtype = 'YSF2'. ENDIF.

\*\* @ Fetch customer master detail CLEAR: lw_active. SELECT SINGLE
active FROM zlog_stlmntvr INTO lw_active WHERE name = lc_name1 AND
active = abap_true. IF sy-subrc NE 0. CLEAR: lw_active. ENDIF.

    SELECT lifnr
           bukrs
           vkorg
           vtweg
           spart
           regio
           ship_to_party
           sold_to_party
           bill_to_party
           payer
      FROM zsce_shrt_cust CLIENT SPECIFIED
      INTO TABLE  lt_shrt_cust
      WHERE mandt = sy-mandt
      AND   bukrs = lw_bukrs
      AND   vkorg = lw_vkorg                                "lc_1010
      AND   vtweg = lc_10
      AND   spart = lc_61.
    IF sy-subrc EQ 0.
      SORT lt_shrt_cust BY lifnr bukrs vkorg vtweg spart.
    ELSE.
      lw_return-type = 'E'.
      CONCATENATE: 'Shortage customer master not maintained for Company code:'(038) "#EC NOTEXT
                   lw_bukrs INTO lw_return-message SEPARATED BY space.
      MESSAGE lw_return-message TYPE 'S' DISPLAY LIKE 'E'.
      LEAVE LIST-PROCESSING.
    ENDIF.

    REFRESH :lt_final_temp,lt_selected_row.
    lt_final_temp = gt_final.
    SORT lt_final_temp BY lifnr unique_ref_no2.
    DELETE ADJACENT DUPLICATES FROM lt_final_temp
                           COMPARING lifnr unique_ref_no2.
    LOOP AT lt_final_temp INTO lw_final.
      lw_fril-lifnr = lw_final-lifnr.
      lw_fril-uniq  = lw_final-unique_ref_no2.
      APPEND lw_fril TO lt_fril.
      CLEAR lw_fril.
    ENDLOOP.

    SORT lt_fril BY lifnr uniq.

    CALL METHOD go_ref_alv->get_selected_rows
      IMPORTING
        et_index_rows = lt_selected_row.

    IF lt_selected_row IS INITIAL.
      MESSAGE 'Please select atleast one row to process'(039) "#EC NOTEXT
                 TYPE 'S' DISPLAY LIKE 'E'.
      RETURN.
    ENDIF.

    REFRESH: lt_final_temp,lt_log_error.
    LOOP AT lt_selected_row INTO lw_selected.
      IF lw_selected-rowtype IS INITIAL.
        READ TABLE gt_final INTO lw_final INDEX lw_selected-index.
        IF sy-subrc EQ 0.
          APPEND lw_final TO lt_final_temp.
          CLEAR lw_final.
        ENDIF.
      ELSE.
        CLEAR lw_fril.
        READ TABLE lt_fril INTO lw_fril INDEX lw_selected-index.
        IF sy-subrc EQ 0.
          READ TABLE gt_final INTO lw_final WITH KEY lifnr = lw_fril-lifnr
                                                     unique_ref_no2 = lw_fril-uniq.
          IF sy-subrc EQ 0.
            APPEND lw_final TO lt_final_temp.
            CLEAR lw_final.
          ENDIF.
        ENDIF.
      ENDIF.
    ENDLOOP.

    lt_final_temp2 = lt_final_temp.
    SORT lt_final_temp2 BY werks.
    DELETE lt_final_temp2 WHERE werks IS INITIAL.
    DELETE ADJACENT DUPLICATES FROM lt_final_temp2 COMPARING werks.
    IF lt_final_temp2 IS NOT INITIAL.
      " Only selected records are in temp table
      " no need to
      SELECT werks
             regio FROM t001w
                   INTO TABLE lt_t001w
                   FOR ALL ENTRIES IN lt_final_temp2
                   WHERE werks = lt_final_temp2-werks.
      IF sy-subrc = 0.
        SORT lt_t001w BY werks.
      ENDIF.
      FREE lt_final_temp2.
    ENDIF.

\*\* BOC Rahul Lal CD 8054640 IF lw_active EQ abap_true AND
lcl_road_sr=\>gw_flag NE abap_true. REFRESH: lt_final_temp3,
lt_shrt_cust. lt_final_temp3 = lt_final_temp. SORT lt_final_temp3 BY
bukrs. DELETE lt_final_temp3 WHERE bukrs IS INITIAL. DELETE ADJACENT
DUPLICATES FROM lt_final_temp3 COMPARING bukrs. IF lt_final_temp3 IS NOT
INITIAL. SELECT lifnr bukrs vkorg vtweg spart regio ship_to_party
sold_to_party bill_to_party payer FROM zsce_shrt_cust CLIENT SPECIFIED
INTO TABLE lt_shrt_cust FOR ALL ENTRIES IN lt_final_temp3 WHERE mandt =
sy-mandt AND bukrs = lt_final_temp3-bukrs AND vkorg = lw_vkorg "lc_1010
AND vtweg = lc_10 AND spart = lc_61. IF sy-subrc EQ 0. SORT lt_shrt_cust
BY lifnr bukrs vkorg vtweg spart. ELSE. lw_return-type = 'E'.
CONCATENATE: 'Shortage customer master not maintained for Company
code:'(038)"#EC NOTEXT lw_bukrs INTO lw_return-message SEPARATED BY
space. MESSAGE lw_return-message TYPE 'S' DISPLAY LIKE 'E'. LEAVE
LIST-PROCESSING. ENDIF. ENDIF. ENDIF. \*\* EOC Rahul Lal CD 8054640

    DATA: lw_adrnumber TYPE zaddrnumber,
          lw_plant     TYPE lifnr.

    IF lcl_road_sr=>gw_flag EQ abap_true.

\*\* BOC by Rahul Lal CD 8052928 \*\* READ TABLE lt_t001w INTO lw_t001w
INDEX 1. \*\* IF sy-subrc EQ 0. \*\* CONCATENATE: 'FCPL' lw_t001w-regio
INTO lw_adrnumber. \*\* SELECT name1 FROM yrtladrc CLIENT SPECIFIED UP
TO 1 ROWS \*\* INTO lw_plant \*\* WHERE client = sy-mandt \*\* AND
addrnumber = lw_adrnumber. \*\* ENDSELECT. \*\* IF sy-subrc NE 0. \*\*
CLEAR lw_plant. \*\* ENDIF. \*\* ENDIF.

      LOOP AT lt_t001w INTO lw_t001w.
        lw_werk_bukrs-bukrs = 'FCPL'.
        lw_werk_bukrs-regio = lw_t001w-regio.
        CONCATENATE: lw_werk_bukrs-bukrs lw_werk_bukrs-regio INTO lw_werk_bukrs-addrnumber.
        APPEND lw_werk_bukrs TO lt_werk_bukrs.
        CLEAR lw_werk_bukrs.
      ENDLOOP.

      IF lt_werk_bukrs IS NOT INITIAL.
        SELECT addrnumber date_from nation name1
          FROM yrtladrc CLIENT SPECIFIED
          INTO TABLE lt_yrtladrc1
          FOR ALL ENTRIES IN lt_werk_bukrs
          WHERE client = sy-mandt
          AND   addrnumber = lt_werk_bukrs-addrnumber.
        IF sy-subrc EQ 0.
          SORT lt_yrtladrc1 BY addrnumber.
        ENDIF.
      ENDIF.

\*\* EOC by Rahul Lal CD 8052928 ENDIF.

    IF lcl_road_sr=>gw_flag NE abap_true.
      LOOP AT lt_final_temp INTO lw_final WHERE account_doc1 IS INITIAL.
        lw_log_error-unq_ref_no = lw_final-unique_ref_no2.
        lw_log_error-status     = 'FCPL-Transpoter invoice or accounting no. not created'(040). "#EC NOTEXT
        APPEND lw_log_error TO lt_log_error.
        CLEAR lw_log_error.
      ENDLOOP.

      DELETE lt_final_temp WHERE invoice1 IS INITIAL
                            OR   account_doc1 IS INITIAL.

      DELETE lt_final_temp WHERE invoice2 IS NOT INITIAL.
    ELSE.

      LOOP AT lt_final_temp INTO lw_final WHERE invoice2 IS INITIAL OR
                                                account_doc2 IS INITIAL.
        IF sy-subrc EQ 0.
          lw_log_error-unq_ref_no = lw_final-unique_ref_no2.
          lw_log_error-status     = 'RIL-To-FCPL invoice or accounting no. is missing'(041). "#EC NOTEXT
          APPEND lw_log_error TO lt_log_error.
          CLEAR lw_log_error.
        ENDIF.
      ENDLOOP.

      DELETE lt_final_temp WHERE invoice2 IS INITIAL
                            OR   account_doc2 IS INITIAL.
      DELETE lt_final_temp WHERE fcpl_by_ril IS NOT INITIAL.
    ENDIF.

    SELECT SINGLE remarks
          FROM zlog_stlmntvr CLIENT SPECIFIED
          INTO lw_dest
          WHERE mandt = sy-mandt
          AND name = lc_qwik_name
          AND kschl = 'H'
          AND active = abap_true..
    IF sy-subrc <> 0.
      CLEAR:lw_dest.
    ENDIF.

    IF lt_final_temp IS NOT INITIAL.
      lt_final_temp1[] = lt_final_temp[].
      SORT : lt_final_temp1 BY invoice2.
      DELETE ADJACENT DUPLICATES FROM lt_final_temp1 COMPARING invoice2.
      DELETE lt_final_temp1 WHERE invoice2 IS INITIAL.
      IF lt_final_temp1[] IS NOT INITIAL.
        IF lcl_road_sr=>gw_flag EQ abap_true AND gw_qwik_flg EQ abap_true.
          LOOP AT lt_final_temp1 INTO  lw_final_temp1.
            lw_inv2-invoice2 = lw_final_temp1-invoice2.
            APPEND lw_inv2 TO lt_inv2.
            CLEAR:lw_inv2.
          ENDLOOP.
          IF  lt_inv2 IS NOT INITIAL.
            CALL FUNCTION 'Z_SCME_GET_VBRK_DATA' DESTINATION lw_dest
              EXPORTING
                it_invoice2 = lt_inv2
              IMPORTING
                et_vbrk     = lt_vbrk1.

            SORT lt_vbrk1 BY invoice2.

            LOOP AT lt_vbrk1 INTO lw_vbrk1.
              CONCATENATE lw_vbrk1-fkdat+6(2) lw_vbrk1-fkdat+4(2) lw_vbrk1-fkdat+0(4)
                INTO lw_vbrk1-fkdat.
              CONCATENATE lw_vbrk1-invoice2 lw_vbrk1-fkdat INTO
               lw_ord SEPARATED BY '/'.

              lw_purch_ord-purch_ord = lw_ord.
              APPEND lw_purch_ord TO lt_purch_ord.
              CLEAR:lw_purch_ord,lw_ord.
            ENDLOOP.

            IF lt_purch_ord IS NOT INITIAL.
              SELECT vbeln
                     fkart
                     bstnk_vf
                     fksto
                     FROM vbrk CLIENT SPECIFIED
                     INTO TABLE lt_val_doc
                     FOR ALL ENTRIES IN lt_purch_ord
                     WHERE mandt = sy-mandt
                     AND  bstnk_vf = lt_purch_ord-purch_ord.
              IF sy-subrc = 0.
                SORT lt_val_doc BY bstnk_vf.
                DELETE lt_val_doc WHERE  fksto <> space.
                DELETE lt_val_doc WHERE  fkart <> 'Z507'.
              ENDIF.
            ENDIF.
          ENDIF.
        ELSE.
          SELECT vbeln fkdat FROM vbrk
                        INTO TABLE lt_vbrk1
                        FOR ALL ENTRIES IN lt_final_temp1
                        WHERE vbeln = lt_final_temp1-invoice2.
          IF sy-subrc EQ 0.
            SORT lt_vbrk1 BY invoice2.
          ENDIF.
        ENDIF.

      ENDIF.

      LOOP AT lt_final_temp INTO lw_final.
        lw_werk_prft-werks = lw_final-werks.
        lw_werk_prft-prctr = lw_final-prctr.
        CALL FUNCTION 'CONVERSION_EXIT_ALPHA_OUTPUT'
          EXPORTING
            input  = lw_final-prctr
          IMPORTING
            output = lw_prctr.

        CONCATENATE: lw_final-werks '_' lw_prctr INTO lw_werk_prft-addrnumber.
        APPEND lw_werk_prft TO lt_werk_prft.
        CLEAR lw_werk_prft.
      ENDLOOP.

      "@ Fetch material
      IF lt_werk_prft IS NOT INITIAL.
        SELECT addrnumber date_from nation name1
          FROM yrtladrc CLIENT SPECIFIED
          INTO TABLE lt_yrtladrc
          FOR ALL ENTRIES IN lt_werk_prft
          WHERE client = sy-mandt
          AND   addrnumber = lt_werk_prft-addrnumber.
        IF sy-subrc EQ 0.
          SORT lt_yrtladrc BY addrnumber.
        ENDIF.
      ENDIF.


      SORT gt_final BY lifnr unique_ref_no2.
      SORT lt_werk_prft BY werks prctr.
      SORT lt_shrt_cust BY bukrs vkorg vtweg spart regio.
      SORT lt_yrtladrc BY addrnumber.

------------------------------------------------------------------------

-   to avoid duplicate invoice creation
        SORT lt_final_temp BY lifnr unique_ref_no2.
        DELETE ADJACENT DUPLICATES FROM lt_final_temp COMPARING lifnr unique_ref_no2.

    ------------------------------------------------------------------------

        LOOP AT lt_final_temp ASSIGNING <lfs_final_temp>." lw_final.
          READ TABLE gt_final INTO lw_final1 WITH KEY lifnr = <lfs_final_temp>-lifnr
                                                      unique_ref_no2 = <lfs_final_temp>-unique_ref_no2
                                                      BINARY SEARCH.
          IF sy-subrc EQ 0 .
            CLEAR lw_tabix.
            lw_tabix = sy-tabix.
            LOOP AT gt_final ASSIGNING <lfs_final> FROM lw_tabix.
              IF <lfs_final>-lifnr EQ  lw_final1-lifnr AND
                 <lfs_final>-unique_ref_no2 EQ  lw_final1-unique_ref_no2.

                lw_total = lw_total + <lfs_final>-cust_credit_amt.
                APPEND <lfs_final> TO lt_final_update.
              ELSE.
                EXIT.
              ENDIF.
            ENDLOOP.

            lw_billingdatain-salesorg      = lw_vkorg.        " lc_1010.
            lw_billingdatain-distr_chan    = lc_10.
            lw_billingdatain-division      = lc_61.
            lw_billingdatain-doc_type      = lw_doctype. "LC_DOCTYPE. "'YSOR'
            lw_billingdatain-ordbilltyp    = lw_billtype. "LC_ORBILLTYPE. "'YSF2'.
            lw_billingdatain-bill_date     = sy-datum.
            lw_billingdatain-price_date    = sy-datum.
            lw_billingdatain-serv_date     = sy-datum.
            IF lcl_road_sr=>gw_flag EQ abap_true.

-          lw_billingdatain-plant         = lw_plant. "FCPL
              READ TABLE lt_t001w INTO lw_t001w WITH KEY werks = <lfs_final_temp>-werks BINARY SEARCH.
              IF sy-subrc = 0.
                CONCATENATE: 'FCPL' lw_t001w-regio INTO lw_werk_bukrs-addrnumber.
                READ TABLE lt_yrtladrc1 INTO lw_yrtladrc1 WITH KEY addrnumber = lw_werk_bukrs-addrnumber BINARY SEARCH.
                IF sy-subrc = 0.
                  lw_billingdatain-plant = lw_yrtladrc1-name1.
                ENDIF.
              ENDIF.
            ELSE.
              lw_billingdatain-plant         = <lfs_final_temp>-werks. "RIL
            ENDIF.

-        LW_BILLINGDATAIN-PLANT         = <LFS_FINAL_TEMP>-WERKS. "'3821'

            IF lcl_road_sr=>gw_flag EQ abap_true.

\*BOC by Narsimhulu 29.10.2018 12:41:28 READ TABLE lt_vbrk1 INTO
lw_vbrk1 WITH KEY invoice2 = `<lfs_final_temp>`{=html}-invoice2 BINARY
SEARCH. IF sy-subrc EQ 0. CONCATENATE lw_vbrk1-fkdat+6(2)
lw_vbrk1-fkdat+4(2) lw_vbrk1-fkdat+0(4) INTO lw_vbrk1-fkdat. CONCATENATE
`<lfs_final_temp>`{=html}-invoice2 lw_vbrk1-fkdat INTO
lw_billingdatain-purch_ord SEPARATED BY '/'. lw_ord =
lw_billingdatain-purch_ord. ENDIF.

          ELSE.
            lw_billingdatain-purch_ord     = <lfs_final_temp>-unique_ref_no2.
          ENDIF.

          lw_billingdatain-profit_ctr    = <lfs_final_temp>-prctr.

          IF lw_active EQ abap_true AND lcl_road_sr=>gw_flag NE abap_true.
            lw_bukrs = <lfs_final_temp>-bukrs.
          ENDIF.

          " Get the region of the plant
          CLEAR lw_t001w.
          READ TABLE lt_t001w INTO lw_t001w WITH KEY werks = <lfs_final_temp>-werks
                                            BINARY SEARCH.
          IF sy-subrc = 0.

            READ TABLE lt_shrt_cust INTO lw_shrt_cust WITH KEY
                                                 bukrs = lw_bukrs
                                                 vkorg = lw_vkorg "lc_1010
                                                 vtweg = lc_10
                                                 spart = lc_61
                                                 regio = lw_t001w-regio
                                                 BINARY SEARCH.
            IF sy-subrc EQ 0.
              lw_billingdatain-ship_to       = lw_shrt_cust-ship_to_party.
              lw_billingdatain-sold_to       = lw_shrt_cust-sold_to_party.
              lw_billingdatain-bill_to       = lw_shrt_cust-bill_to_party.
              lw_billingdatain-payer         = lw_shrt_cust-payer.
            ENDIF.
          ENDIF.
          READ TABLE lt_werk_prft INTO lw_werk_prft WITH KEY werks = <lfs_final_temp>-werks
                                                             prctr = <lfs_final_temp>-prctr
                                                             BINARY SEARCH.
          IF sy-subrc EQ 0.
            READ TABLE lt_yrtladrc INTO lw_yrtladrc WITH KEY
                                                 addrnumber = lw_werk_prft-addrnumber
                                                 BINARY SEARCH.
            IF sy-subrc EQ 0.
              lw_billingdatain-material = lw_yrtladrc-name1.
            ENDIF.
          ENDIF.
          IF lcl_road_sr=>gw_flag EQ abap_true.
            lw_billingdatain-material = lw_zlog_stlmntvr-matnr.
            lw_billingdatain-profit_ctr = lw_zlog_stlmntvr-remarks.
          ENDIF.

          lw_billingdatain-req_qty       = 1.
          lw_billingdatain-currency      = 'INR'.
          lw_billingdatain-short_text    = 'LIQUIDATED DAMAGE'.
          lw_billingdatain-taxcl_1mat    = '1'.
          lw_billingdatain-no_matmast    = 'X'.
          lw_billingdatain-sales_unit    = 'LS'.
          lw_billingdatain-itm_number    = 10.
          lw_billingdatain-incoterms1    = 'EXW'.

          lw_billingdatain-incoterms2    = gw_inco2.

          lw_billingdatain-item_categ    = 'L2N'.

          lw_billingdatain-payment_terms = 'Z003'.
          lw_billingdatain-acctasgnmt    = 'MR'.
          lw_billingdatain-no_matmast    = 'X'.
          lw_billingdatain-country       = 'IN'.

          APPEND lw_billingdatain TO lt_billingdatain.
          CLEAR lw_billingdatain.

          lw_creatordatain-created_by = sy-uname.
          lw_creatordatain-created_on = sy-datum.


          lw_conditiondatain-data_index = '10'.

-        lw_conditiondatain-cond_type = 'YSAP'.
            lw_conditiondatain-cond_type = 'YSHR'.      " Changed by Schandra / Swathi Date 09/01/2020 CD 8035251.
            lw_conditiondatain-cond_value = lw_total .
            lw_conditiondatain-cond_curr = 'INR'.
            lw_conditiondatain-cond_p_unt = '1'.
            lw_conditiondatain-cond_d_unt = 'LS'.
            APPEND lw_conditiondatain TO lt_conditiondatain.
            CLEAR: lw_conditiondatain.

-        IF gw_qwik_flg = abap_true.
               IF lcl_road_sr=>gw_flag EQ abap_true.

                 READ TABLE lt_val_doc INTO lw_val_doc WITH KEY  bstnk_vf = lw_ord
                                                    BINARY SEARCH.
                 IF sy-subrc = 0.
                   lw_return-type = 'S'.
                   lw_return-message = 'Success'(044).
                   APPEND lw_return TO lt_return.
                   CLEAR:lw_return.

                   lw_success-bill_doc = lw_val_doc-vbeln.
                   APPEND  lw_success TO  lt_success.
                   CLEAR:lw_success.

                 ELSE.

                   CALL FUNCTION 'BAPI_BILLINGDOC_CREATEMULTIPLE'
                     EXPORTING
                       creatordatain   = lw_creatordatain
                       testrun         = lw_testrun
                     TABLES
                       billingdatain   = lt_billingdatain
                       conditiondatain = lt_conditiondatain
                       return          = lt_return
                       success         = lt_success.
                 ENDIF.

               ELSE.

                 CALL FUNCTION 'Z_SCME_BILLINGDOC_CREATEMULTI' DESTINATION lw_dest
                   EXPORTING
                     im_creatordatain   = lw_creatordatain
                     im_testrun         = lw_testrun
                   TABLES
                     lt_billingdatain   = lt_billingdatain
                     lt_conditiondatain = lt_conditiondatain
                     lt_return          = lt_return
                     lt_success         = lt_success.
               ENDIF.

             ELSE.

               CALL FUNCTION 'BAPI_BILLINGDOC_CREATEMULTIPLE'
                 EXPORTING
                   creatordatain   = lw_creatordatain
                   testrun         = lw_testrun
                 TABLES
                   billingdatain   = lt_billingdatain
                   conditiondatain = lt_conditiondatain
                   return          = lt_return
                   success         = lt_success.

             ENDIF.

             READ TABLE lt_return INTO lw_return WITH KEY type = 'E'.
             IF sy-subrc EQ 0.
               lw_log_error-unq_ref_no = <lfs_final_temp>-unique_ref_no2.
               lw_log_error-status     = lw_return-message.
               APPEND lw_log_error TO lt_log_error.
               CLEAR lw_log_error.
               IF gw_qwik_flg = abap_false.
                 CALL FUNCTION 'BAPI_TRANSACTION_ROLLBACK'.
               ENDIF.
             ELSE.
               READ TABLE lt_success INTO lw_success INDEX 1.
               IF sy-subrc EQ 0 AND lw_success-bill_doc IS NOT INITIAL.
                 IF gw_qwik_flg = abap_false.
                   CALL FUNCTION 'BAPI_TRANSACTION_COMMIT'
                     EXPORTING
                       wait = 'X'.
                 ENDIF.
                 CLEAR lw_flag.
                 IF lcl_road_sr=>gw_flag NE abap_true.
                   <lfs_final_temp>-invoice2 = lw_success-bill_doc.
                   APPEND <lfs_final_temp>-invoice2 TO lt_xblnr.

                   UPDATE zsce_shortage_gt SET invoice2 = <lfs_final_temp>-invoice2
                                               WHERE lifnr = <lfs_final_temp>-lifnr

-                                          AND   tknum = <lfs_final_temp>-tknum

-                                          AND   vbeln = <lfs_final_temp>-vbeln
                                              AND   unique_ref_no2 = <lfs_final_temp>-unique_ref_no2.
                  IF sy-subrc EQ 0.
                    lw_flag = abap_true.
                  ENDIF.

                ELSE.
                  <lfs_final_temp>-fcpl_by_ril = lw_success-bill_doc.
                  APPEND <lfs_final_temp>-fcpl_by_ril TO lt_xblnr.
                  UPDATE zsce_shortage_gt SET fcpl_by_ril = <lfs_final_temp>-fcpl_by_ril
                                              WHERE lifnr = <lfs_final_temp>-lifnr

-                                          AND   tknum = <lfs_final_temp>-tknum  "commented by RIGV_010 for updating all the line items

-                                          AND   vbeln = <lfs_final_temp>-vbeln  "commented by RIGV_010 for updating all the line items
                                              AND   unique_ref_no2 = <lfs_final_temp>-unique_ref_no2.
                  IF sy-subrc EQ 0.
                    lw_flag = abap_true.
                  ENDIF.

                ENDIF.

                lw_log_error-unq_ref_no = lw_final-unique_ref_no2.
                lw_log_error-invoice    = lw_success-bill_doc.
                lw_log_error-status     = 'Success'(044).     "#EC NOTEXT
                APPEND lw_log_error TO lt_log_error.
                CLEAR lw_log_error.
              ENDIF.
            ENDIF.
            CLEAR : lw_total, lw_final,lw_conditiondatain.
            REFRESH : lt_return, lt_success,lt_conditiondatain,
                      lt_billingdatain.
          ENDIF.
        ENDLOOP.

    ENDIF.

    IF lw_flag EQ abap_true. COMMIT WORK. CLEAR lw_flag. ENDIF.

    IF gw_qwik_flg = abap_true. IF lw_dest IS NOT INITIAL. "@ Fetch
    accounting no. based on invoice no. SORT lt_xblnr BY table_line.
    DELETE lt_xblnr WHERE table_line IS INITIAL. DELETE ADJACENT
    DUPLICATES FROM lt_xblnr COMPARING table_line. IF lt_xblnr IS NOT
    INITIAL.

            CALL FUNCTION 'Z_SCE_QWIK_LD_DATA' DESTINATION lw_dest
              EXPORTING
                it_xblnr = lt_xblnr
              IMPORTING
                et_bkpf  = lt_bkpf.

            SORT lt_bkpf BY xblnr.
          ENDIF.
        ENDIF.

    ELSE. "@ for created invoice fetch accounting no. SORT lt_xblnr BY
    table_line. DELETE ADJACENT DUPLICATES FROM lt_xblnr COMPARING
    table_line. IF lt_xblnr IS NOT INITIAL. DO 5 TIMES. SELECT bukrs
    belnr gjahr xblnr FROM bkpf CLIENT SPECIFIED INTO TABLE lt_bkpf FOR
    ALL ENTRIES IN lt_xblnr WHERE mandt = sy-mandt AND xblnr =
    lt_xblnr-table_line AND blart = 'RV'. IF sy-subrc EQ 0. SORT lt_bkpf
    BY xblnr. EXIT. ELSE. WAIT UP TO 1 SECONDS. ENDIF. ENDDO. ENDIF.
    ENDIF. REFRESH lt_xblnr.

    "@ update invoice2 and credit not SORT lt_final_temp BY lifnr tknum
    vbeln bill_doc_no unique_ref_no2. LOOP AT gt_final ASSIGNING
    `<lfs_final>`{=html}. READ TABLE lt_final_temp INTO lw_final WITH
    KEY lifnr = `<lfs_final>`{=html}-lifnr

-                                  tknum = <lfs_final>-tknum

-                                  vbeln = <lfs_final>-vbeln

-                                  bill_doc_no = <lfs_final>-bill_doc_no
                                      unique_ref_no2 = <lfs_final>-unique_ref_no2
                                      BINARY SEARCH.
        IF sy-subrc EQ 0.
          IF lw_final-invoice2 IS NOT INITIAL.
            <lfs_final>-invoice2 = lw_final-invoice2.
            READ TABLE lt_bkpf INTO lw_bkpf WITH KEY xblnr = lw_final-invoice2 BINARY SEARCH.
            IF sy-subrc EQ 0.
              <lfs_final>-account_doc2 = lw_bkpf-belnr.
            ENDIF.
          ENDIF.

          IF lw_final-fcpl_by_ril IS NOT INITIAL.
            <lfs_final>-fcpl_by_ril = lw_final-fcpl_by_ril.
            READ TABLE lt_bkpf INTO lw_bkpf WITH KEY xblnr = lw_final-fcpl_by_ril BINARY SEARCH.
            IF sy-subrc EQ 0.
              <lfs_final>-account_doc3 = lw_bkpf-belnr.
            ENDIF.
          ENDIF.
        ENDIF.

    ENDLOOP.

    IF go_ref_alv IS BOUND. CALL METHOD
    go_ref_alv-\>refresh_table_display( ). ENDIF.

    " Displaying log in popup, whether invoice created success or not IF
    lt_log_error IS NOT INITIAL. lcl_road_sr=\>display_log( lt_log =
    lt_log_error ). ENDIF.

    ENDMETHOD. "create_invoice_ril_fcpl METHOD display_irn_status.

    TYPES:BEGIN OF lty_fcpl_ril, lifnr TYPE lifnr, uniq TYPE
    zunq_ref_no2, END OF lty_fcpl_ril,

           BEGIN OF lty_zeinv_signed,
              trnid TYPE  ztrnid,
             vbeln TYPE   vbeln_vf,
             status   TYPE zeinv_status,
             stat_flag TYPE   zeinv_flag,
           END OF lty_zeinv_signed.

    DATA:lt_final_temp TYPE TABLE OF lty_final, lt_final_tmp TYPE TABLE
    OF lty_final, lt_selected_row TYPE TABLE OF lvc_s\_row, lw_selected
    TYPE lvc_s\_row, lw_final TYPE lty_final, lw_final_tmp TYPE
    lty_final, lw_fril TYPE lty_fcpl_ril, lt_fril TYPE TABLE OF
    lty_fcpl_ril, lt_zeinv_signed TYPE STANDARD TABLE OF
    lty_zeinv_signed, lw_zeinv_signed TYPE lty_zeinv_signed, lw_invoice
    TYPE zinvoice1, lw_einv_ret TYPE bapiret2, lw_return TYPE bapiret2,
    lt_einv_ret TYPE bapiret2_t, lw_tabix TYPE sy-tabix, lw_dest TYPE
    char70, lt_invoice_in TYPE STANDARD TABLE OF
    zsce_invoice_irn_status_s, lw_invoice_in TYPE
    zsce_invoice_irn_status_s, lt_invoice_out TYPE STANDARD TABLE OF
    zsce_invoice_irn_status_s.

    CONSTANTS:lc_qwik_name TYPE rvari_vnam VALUE
    'ZSCM_QWIK_CROSSSERVEER_LD_RFC'.

    FIELD-SYMBOLS:`<lfs_final>`{=html} TYPE lty_final.

    CLEAR:lt_final_temp,lt_selected_row. lt_final_temp = gt_final.

    SORT lt_final_temp BY lifnr unique_ref_no2. DELETE ADJACENT
    DUPLICATES FROM lt_final_temp COMPARING lifnr unique_ref_no2. LOOP
    AT lt_final_temp INTO lw_final. lw_fril-lifnr = lw_final-lifnr.
    lw_fril-uniq = lw_final-unique_ref_no2. APPEND lw_fril TO lt_fril.
    CLEAR lw_fril. ENDLOOP.

    SORT lt_fril BY lifnr uniq.

    CALL METHOD go_ref_alv-\>get_selected_rows IMPORTING et_index_rows =
    lt_selected_row.

    IF lt_selected_row IS INITIAL. MESSAGE 'Select atleast one row to
    process'(039) "#EC NOTEXT TYPE 'S' DISPLAY LIKE 'E'. RETURN. ENDIF.

    LOOP AT lt_selected_row INTO lw_selected. IF lw_selected-rowtype IS
    INITIAL. READ TABLE gt_final INTO lw_final INDEX lw_selected-index.
    IF sy-subrc EQ 0. APPEND lw_final TO lt_final_temp. CLEAR lw_final.
    ENDIF. ELSE. CLEAR lw_fril. READ TABLE lt_fril INTO lw_fril INDEX
    lw_selected-index. IF sy-subrc EQ 0. READ TABLE gt_final INTO
    lw_final WITH KEY lifnr = lw_fril-lifnr unique_ref_no2 =
    lw_fril-uniq. IF sy-subrc EQ 0. APPEND lw_final TO lt_final_temp.
    CLEAR lw_final. ENDIF. ENDIF. ENDIF. ENDLOOP.

    IF p_fril EQ abap_true OR p_rcust EQ abap_true.

        IF p_fril EQ abap_true.
          CLEAR:lt_invoice_in.
          LOOP AT lt_final_temp ASSIGNING  <lfs_final>.
            CALL FUNCTION 'CONVERSION_EXIT_ALPHA_INPUT'
              EXPORTING
                input  = <lfs_final>-invoice2
              IMPORTING
                output = <lfs_final>-invoice2.

            lw_invoice_in-invoice =  <lfs_final>-invoice2.
            APPEND lw_invoice_in TO  lt_invoice_in.
            CLEAR:lw_invoice_in.
          ENDLOOP.
        ENDIF.

        IF p_rcust EQ abap_true.
          CLEAR:lt_invoice_in.
          LOOP AT lt_final_temp ASSIGNING  <lfs_final>.
            CALL FUNCTION 'CONVERSION_EXIT_ALPHA_INPUT'
              EXPORTING
                input  = <lfs_final>-invoice3
              IMPORTING
                output = <lfs_final>-invoice3.

            lw_invoice_in-invoice =  <lfs_final>-invoice3.
            APPEND lw_invoice_in TO  lt_invoice_in.
            CLEAR:lw_invoice_in.
          ENDLOOP.
        ENDIF.

        SELECT SINGLE remarks
        FROM zlog_stlmntvr CLIENT SPECIFIED
        INTO lw_dest
        WHERE mandt = sy-mandt
        AND name = lc_qwik_name
        AND kschl = 'H'
        AND active = abap_true..
        IF sy-subrc <> 0.
          CLEAR:lw_dest.
        ENDIF.

        IF lw_dest IS NOT INITIAL AND lt_invoice_in IS NOT INITIAL.

          CALL FUNCTION 'Z_SCME_GET_IRN_STATUS' DESTINATION lw_dest
            EXPORTING
              it_invoice = lt_invoice_in
            IMPORTING
              et_invoice = lt_invoice_out.

          SORT lt_invoice_out  BY invoice.

          IF p_fril EQ abap_true.
            LOOP AT gt_final ASSIGNING <lfs_final>.
              READ TABLE  lt_invoice_out INTO  lw_invoice_in
                                         WITH  KEY invoice = <lfs_final>-invoice2
                                         BINARY SEARCH.
              IF sy-subrc = 0.
                <lfs_final>-irn_msg = lw_invoice_in-irn_msg.
                <lfs_final>-irn_stat_flag = lw_invoice_in-irn_stat_flag.
              ENDIF.
              CLEAR:lw_invoice_in.
            ENDLOOP.
          ENDIF.

          IF p_fril EQ abap_true.
            LOOP AT gt_final ASSIGNING <lfs_final>.
              READ TABLE  lt_invoice_out INTO  lw_invoice_in
                                         WITH  KEY invoice = <lfs_final>-invoice3
                                         BINARY SEARCH.
              IF sy-subrc = 0.
                <lfs_final>-irn_msg = lw_invoice_in-irn_msg.
                <lfs_final>-irn_stat_flag = lw_invoice_in-irn_stat_flag.
              ENDIF.
              CLEAR:lw_invoice_in.
            ENDLOOP.
          ENDIF.

        ENDIF.

    ELSE. CLEAR:lt_final_tmp. lt_final_tmp = lt_final_temp. IF p_fcust =
    abap_true.

          CLEAR:lt_invoice_in.
          LOOP AT lt_final_temp ASSIGNING  <lfs_final>.
            CALL FUNCTION 'CONVERSION_EXIT_ALPHA_INPUT'
              EXPORTING
                input  = <lfs_final>-invoice3
              IMPORTING
                output = <lfs_final>-invoice3.

            lw_invoice_in-invoice =  <lfs_final>-invoice3.
            APPEND lw_invoice_in TO  lt_invoice_in.
            CLEAR:lw_invoice_in.
          ENDLOOP.

          IF  lt_invoice_in IS NOT INITIAL.

            CALL FUNCTION 'Z_SCME_GET_IRN_STATUS'
              EXPORTING
                it_invoice = lt_invoice_in
              IMPORTING
                et_invoice = lt_invoice_out.

            SORT lt_invoice_out  BY invoice.

            LOOP AT gt_final ASSIGNING <lfs_final>.
              READ TABLE  lt_invoice_out INTO  lw_invoice_in
                                         WITH  KEY invoice = <lfs_final>-invoice3
                                         BINARY SEARCH.
              IF sy-subrc = 0.
                <lfs_final>-irn_msg = lw_invoice_in-irn_msg.
                <lfs_final>-irn_stat_flag = lw_invoice_in-irn_stat_flag.
              ENDIF.
              CLEAR:lw_invoice_in.
            ENDLOOP.

          ENDIF.

        ELSE.

          SORT  lt_final_tmp BY invoice1.
          DELETE  lt_final_tmp WHERE  invoice1 IS INITIAL.
          DELETE ADJACENT DUPLICATES FROM  lt_final_tmp COMPARING  invoice1.
          IF  lt_final_tmp IS NOT INITIAL.

            SELECT trnid
                   vbeln
                   status
                   stat_flag
                   FROM zeinv_signed CLIENT SPECIFIED
                   INTO TABLE lt_zeinv_signed
                   FOR ALL ENTRIES IN lt_final_tmp
                   WHERE mandt = sy-mandt
                   AND  vbeln = lt_final_tmp-invoice1.
            IF  sy-subrc = 0.
              SORT  lt_zeinv_signed BY vbeln.
            ENDIF.


            LOOP AT gt_final ASSIGNING <lfs_final>.

              CLEAR:lw_invoice.
              CALL FUNCTION 'CONVERSION_EXIT_ALPHA_INPUT'
                EXPORTING
                  input  = <lfs_final>-invoice1
                IMPORTING
                  output = lw_invoice.

              READ TABLE lt_zeinv_signed INTO lw_zeinv_signed
                                         WITH  KEY vbeln =  lw_invoice
                                         BINARY SEARCH.
              IF sy-subrc = 0.
                <lfs_final>-irn_stat_flag = lw_zeinv_signed-stat_flag.
              ENDIF.
              CLEAR:lw_zeinv_signed.
            ENDLOOP.
          ENDIF.

          CLEAR:lt_final_tmp.
          lt_final_tmp = lt_final_temp.
          SORT  lt_final_tmp BY invoice1.
          DELETE  lt_final_tmp WHERE  invoice1 IS INITIAL.
          DELETE ADJACENT DUPLICATES FROM  lt_final_tmp COMPARING  invoice1.

          LOOP AT lt_zeinv_signed INTO lw_zeinv_signed.
            READ TABLE  lt_final_tmp ASSIGNING <lfs_final>
                                     WITH KEY invoice1 = lw_zeinv_signed-vbeln
                                     BINARY SEARCH.
            IF sy-subrc = 0.
              <lfs_final>-irn_stat_flag = abap_true.
            ENDIF.
          ENDLOOP.
          "records which is not found in zeinv_signed table
          DELETE lt_final_tmp WHERE irn_stat_flag = abap_true.



          LOOP AT lt_final_tmp INTO lw_final.
            CLEAR:lw_einv_ret,lt_einv_ret.

            CALL FUNCTION 'Z_PTC_EINV_POST'
              EXPORTING
                iv_vbeln                   = lw_final-invoice1
              IMPORTING
                ex_return                  = lw_einv_ret
                et_return                  = lt_einv_ret
              EXCEPTIONS
                argument_not_found         = 1
                plugin_not_active          = 2
                internal_error             = 3
                http_others                = 4
                http_communication_failure = 5
                http_invalid_state         = 6
                http_processing_failed     = 7
                http_invalid_timeout       = 8
                OTHERS                     = 9.

            CLEAR:lw_return.
            READ TABLE lt_einv_ret INTO lw_return WITH KEY type = 'E'.

            IF lw_return-type = 'E' OR  lw_einv_ret-type  = 'E'.
              CLEAR:lw_final_tmp.
              READ TABLE  gt_final INTO lw_final_tmp  WITH  KEY invoice1 = lw_final-invoice1.
              IF sy-subrc = 0.
                CLEAR:lw_tabix .
                lw_tabix =  sy-tabix.
                LOOP AT gt_final ASSIGNING <lfs_final> FROM lw_tabix.
                  IF   <lfs_final>-invoice1 <> lw_final-invoice1.
                    EXIT.
                  ENDIF.

                  IF lw_einv_ret-message IS NOT INITIAL.
                    <lfs_final>-irn_stat_flag = lw_einv_ret-type.
                    <lfs_final>-irn_msg = lw_einv_ret-message.
                  ELSE.
                    <lfs_final>-irn_stat_flag = lw_return-type.
                    <lfs_final>-irn_msg = lw_return-message.
                  ENDIF.
                ENDLOOP.
              ENDIF.
            ENDIF.
          ENDLOOP.

          IF  lt_final_tmp IS NOT INITIAL.

            " Again used same select query to check invoice posted by Z_PTC_EINV_POST
            SELECT trnid
                   vbeln
                   status
                   stat_flag
                   FROM zeinv_signed CLIENT SPECIFIED
                   INTO TABLE lt_zeinv_signed
                   FOR ALL ENTRIES IN lt_final_tmp
                   WHERE mandt = sy-mandt
                   AND  vbeln = lt_final_tmp-invoice1.
            IF  sy-subrc = 0.
              SORT  lt_zeinv_signed BY vbeln.
            ENDIF.

            LOOP AT gt_final ASSIGNING <lfs_final>.

              CLEAR:lw_invoice.
              CALL FUNCTION 'CONVERSION_EXIT_ALPHA_INPUT'
                EXPORTING
                  input  = <lfs_final>-invoice1
                IMPORTING
                  output = lw_invoice.

              READ TABLE lt_zeinv_signed INTO lw_zeinv_signed
                                         WITH  KEY vbeln =  lw_invoice
                                         BINARY SEARCH.
              IF sy-subrc = 0.
                <lfs_final>-irn_stat_flag = lw_zeinv_signed-stat_flag.
              ENDIF.
              CLEAR:lw_zeinv_signed.
            ENDLOOP.
          ENDIF.
        ENDIF.

    ENDIF.

    IF go_ref_alv IS BOUND. CALL METHOD
    go_ref_alv-\>refresh_table_display( ). ENDIF.

    ENDMETHOD. "display_irn_status

    METHOD road_ril_to_cust_fetch_data.

    TYPES: BEGIN OF lty_bkpf, bukrs TYPE bukrs, belnr TYPE belnr_d,
    gjahr TYPE gjahr, xblnr TYPE xblnr1, END OF lty_bkpf,

             BEGIN OF lty_vbrk,
             vbeln TYPE vbeln_vf,
             vtweg TYPE vtweg,
             inco1 TYPE inco1,
             kunrg TYPE kunrg,
             spart TYPE spart,
             END OF lty_vbrk,

             BEGIN OF lty_lips,
             vbeln TYPE vbeln_vl,
             posnr TYPE posnr_vl,
             vgbel TYPE vgbel,

-         vbtyv TYPE vbtyp,
             END OF lty_lips,

             BEGIN OF lty_kna1,
               kunnr TYPE kunnr,
               name1 TYPE name1_gp,
             END OF   lty_kna1,


             BEGIN OF lty_likp,
               vbeln TYPE vbeln,
             END OF   lty_likp.

    DATA: lw_shortage TYPE zsce_shortage_gt, lw_final TYPE lty_final,
    lt_lips TYPE TABLE OF lty_lips, \*\* lt_vbap TYPE TABLE OF lty_lips,
    \*\* lw_vbap TYPE lty_lips, lt_lips_t TYPE TABLE OF lty_lips,
    lw_lips TYPE lty_lips, lt_shortage TYPE TABLE OF zsce_shortage_gt,
    lt_likp TYPE TABLE OF lty_likp, lw_likp TYPE lty_likp, lt_likp_t
    TYPE TABLE OF lty_likp, lt_vbrk TYPE TABLE OF lty_vbrk, lt_vbrk_t
    TYPE TABLE OF lty_vbrk, lw_vbrk TYPE lty_vbrk, lt_kna1 TYPE TABLE OF
    lty_kna1, lt_kna1_t TYPE TABLE OF lty_kna1, lw_kna1 TYPE lty_kna1,
    lt_xblnr TYPE TABLE OF xblnr1, lt_bkpf TYPE TABLE OF lty_bkpf,
    lw_bkpf TYPE lty_bkpf, lt_chrg_code TYPE RANGE OF kschl,
    lw_chrg_code LIKE LINE OF lt_chrg_code.

    FIELD-SYMBOLS:`<lfs_dcpi>`{=html} LIKE LINE OF s_dcpi.

    REFRESH: gt_zsce_shortage_gt, gt_final.

    IF s_date\[\] IS INITIAL. MESSAGE 'Date should not be initial'(021)
    TYPE 'S' DISPLAY LIKE 'E'. "#EC NOTEXT

-    LEAVE TO SCREEN SY-DYNNR.

-    RETURN.
        CLEAR:gv_flg. gv_flg = 'X'.
        EXIT.

    ENDIF.

    LOOP AT s_dcpi ASSIGNING `<lfs_dcpi>`{=html}. CALL FUNCTION
    'CONVERSION_EXIT_ALPHA_INPUT' EXPORTING input =
    `<lfs_dcpi>`{=html}-low IMPORTING output = `<lfs_dcpi>`{=html}-low.
    ENDLOOP.

    REFRESH gt_zsce_shortage_gt.

    IF p_petc = abap_true. IF p_rsr_o = 'X'. SELECT \* FROM
    zsce_shortage_gt CLIENT SPECIFIED INTO TABLE gt_zsce_shortage_gt
    WHERE mandt = sy-mandt AND bill_doc_no IN s_dcpi AND ro_outdate IN
    s_date AND scrtype IN ('OBRO',' '). ELSEIF p_rsr_i = abap_true.
    SELECT \* FROM zsce_shortage_gt CLIENT SPECIFIED INTO TABLE
    gt_zsce_shortage_gt WHERE mandt = sy-mandt AND bill_doc_no IN s_dcpi
    AND ro_outdate IN s_date AND scrtype = 'INRO'. ELSE. SELECT \* FROM
    zsce_shortage_gt CLIENT SPECIFIED INTO TABLE gt_zsce_shortage_gt
    WHERE mandt = sy-mandt AND bill_doc_no IN s_dcpi AND ro_outdate IN
    s_date. ENDIF. ELSE. SELECT \* FROM zsce_shortage_gt CLIENT
    SPECIFIED INTO TABLE gt_zsce_shortage_gt WHERE mandt = sy-mandt AND
    bill_doc_no IN s_dcpi AND ro_outdate IN s_date. ENDIF.

    IF sy-subrc EQ 0. IF p_cgr = abap_true. lw_chrg_code-sign = 'I'.
    lw_chrg_code-option = 'EQ'. lw_chrg_code-low = 'YGAS'. APPEND
    lw_chrg_code TO lt_chrg_code. CLEAR : lw_chrg_code-low.
    lw_chrg_code-low = 'YRAR'. APPEND lw_chrg_code TO lt_chrg_code.
    CLEAR : lw_chrg_code.

-      DELETE gt_zsce_shortage_gt  WHERE chrg_code NE 'YGAS'.
          DELETE gt_zsce_shortage_gt  WHERE chrg_code NOT IN lt_chrg_code.
          IF gt_zsce_shortage_gt IS INITIAL.
            MESSAGE 'No data found'(022) TYPE 'S' DISPLAY LIKE 'E'.
            CLEAR:gv_flg. gv_flg = 'X'.
            EXIT.
          ENDIF.
        ENDIF.
        "ADDED BY P10068208 CD 8053208 TR  RD2K9A3BNU
        IF p_ubil = abap_true.
          DELETE gt_zsce_shortage_gt  WHERE chrg_code NE 'YUNB'.
          IF gt_zsce_shortage_gt IS INITIAL.
            MESSAGE 'No data found'(022) TYPE 'S' DISPLAY LIKE 'E'.
            CLEAR:gv_flg. gv_flg = 'X'.
            EXIT.
          ENDIF.
        ENDIF.
        "ADDED BY P10068208 CD 8053208 TR  RD2K9A3BNU
        SORT gt_zsce_shortage_gt BY bill_doc_no.

    ELSE. MESSAGE 'No data found for given query'(023) TYPE 'S' DISPLAY
    LIKE 'E'. "#EC NOTEXT

-    LEAVE TO SCREEN SY-DYNNR.
        CLEAR:gv_flg. gv_flg = 'X'.
        EXIT.

    ENDIF.

    LOOP AT gt_zsce_shortage_gt INTO lw_shortage. IF
    lw_shortage-invoice1 IS NOT INITIAL. APPEND lw_shortage-invoice1 TO
    lt_xblnr. ENDIF.

        IF lw_shortage-invoice2 IS NOT INITIAL.
          APPEND lw_shortage-invoice2 TO lt_xblnr.
        ENDIF.

        IF lw_shortage-fcpl_by_ril IS NOT INITIAL.
          APPEND lw_shortage-fcpl_by_ril TO lt_xblnr.
        ENDIF.

    ENDLOOP.

    "@ Fetching accounting no. based on invoice no. SORT lt_xblnr BY
    table_line. DELETE lt_xblnr WHERE table_line IS INITIAL. DELETE
    ADJACENT DUPLICATES FROM lt_xblnr COMPARING table_line. IF lt_xblnr
    IS NOT INITIAL. SELECT bukrs belnr gjahr xblnr FROM bkpf CLIENT
    SPECIFIED INTO TABLE lt_bkpf FOR ALL ENTRIES IN lt_xblnr WHERE mandt
    = sy-mandt AND xblnr = lt_xblnr-table_line AND blart IN
    ('RV','DW')." 'AV' IF sy-subrc EQ 0. SORT lt_bkpf BY xblnr. ENDIF.
    ENDIF. REFRESH lt_xblnr.

    IF s_vtweg IS NOT INITIAL AND s_spart IS NOT INITIAL. "@ fetch
    incoterm REFRESH lt_shortage. lt_shortage = gt_zsce_shortage_gt.
    SORT lt_shortage BY bill_doc_no. DELETE lt_shortage WHERE
    bill_doc_no IS INITIAL. DELETE ADJACENT DUPLICATES FROM lt_shortage
    COMPARING bill_doc_no. IF lt_shortage IS NOT INITIAL. SELECT vbeln
    vtweg inco1 kunrg spart FROM vbrk CLIENT SPECIFIED INTO TABLE
    lt_vbrk FOR ALL ENTRIES IN lt_shortage WHERE mandt = sy-mandt AND
    vbeln = lt_shortage-bill_doc_no AND vtweg IN s_vtweg AND spart IN
    s_spart. IF sy-subrc EQ 0. SORT lt_vbrk BY vbeln vtweg spart.

          ENDIF.
        ENDIF.
        REFRESH lt_shortage.

    ELSEIF s_vtweg IS NOT INITIAL AND s_spart IS INITIAL. "@ fetch
    incoterm REFRESH lt_shortage. lt_shortage = gt_zsce_shortage_gt.
    SORT lt_shortage BY bill_doc_no. DELETE lt_shortage WHERE
    bill_doc_no IS INITIAL. DELETE ADJACENT DUPLICATES FROM lt_shortage
    COMPARING bill_doc_no. IF lt_shortage IS NOT INITIAL. SELECT vbeln
    vtweg inco1 kunrg spart FROM vbrk CLIENT SPECIFIED INTO TABLE
    lt_vbrk FOR ALL ENTRIES IN lt_shortage WHERE mandt = sy-mandt AND
    vbeln = lt_shortage-bill_doc_no AND vtweg IN s_vtweg. IF sy-subrc
    EQ 0. SORT lt_vbrk BY vbeln vtweg. ENDIF. ENDIF. REFRESH
    lt_shortage. ELSEIF s_vtweg IS INITIAL AND s_spart IS NOT INITIAL."@
    fetch incoterm REFRESH lt_shortage. lt_shortage =
    gt_zsce_shortage_gt. SORT lt_shortage BY bill_doc_no. DELETE
    lt_shortage WHERE bill_doc_no IS INITIAL. DELETE ADJACENT DUPLICATES
    FROM lt_shortage COMPARING bill_doc_no. IF lt_shortage IS NOT
    INITIAL. SELECT vbeln vtweg inco1 kunrg spart FROM vbrk CLIENT
    SPECIFIED INTO TABLE lt_vbrk FOR ALL ENTRIES IN lt_shortage WHERE
    mandt = sy-mandt AND vbeln = lt_shortage-bill_doc_no AND spart IN
    s_spart. IF sy-subrc EQ 0. SORT lt_vbrk BY vbeln spart. ENDIF.
    ENDIF. REFRESH lt_shortage. ELSEIF s_vtweg IS INITIAL AND s_vtweg IS
    INITIAL. REFRESH lt_shortage. lt_shortage = gt_zsce_shortage_gt.
    SORT lt_shortage BY bill_doc_no. DELETE lt_shortage WHERE
    bill_doc_no IS INITIAL. DELETE ADJACENT DUPLICATES FROM lt_shortage
    COMPARING bill_doc_no. IF lt_shortage IS NOT INITIAL. SELECT vbeln
    vtweg inco1 kunrg spart FROM vbrk CLIENT SPECIFIED INTO TABLE
    lt_vbrk FOR ALL ENTRIES IN lt_shortage WHERE mandt = sy-mandt AND
    vbeln = lt_shortage-bill_doc_no. IF sy-subrc EQ 0. SORT lt_vbrk BY
    vbeln. ENDIF. ENDIF. REFRESH lt_shortage. ENDIF.

    lt_vbrk_t = lt_vbrk. SORT lt_vbrk_t BY kunrg. DELETE lt_vbrk_t WHERE
    kunrg IS INITIAL. DELETE ADJACENT DUPLICATES FROM lt_vbrk_t
    COMPARING kunrg. IF lt_vbrk_t IS NOT INITIAL. SELECT kunnr name1
    FROM kna1 INTO TABLE lt_kna1 FOR ALL ENTRIES IN lt_vbrk_t WHERE
    kunnr = lt_vbrk_t-kunrg. IF sy-subrc = 0. SORT lt_kna1 BY kunnr.
    ENDIF. ENDIF.

    "@ fetch incoterm

-   REFRESH lt_shortage.

-   lt_shortage = gt_zsce_shortage_gt.

-   SORT lt_shortage BY bill_doc_no.

-   DELETE lt_shortage WHERE bill_doc_no IS INITIAL.

-   DELETE ADJACENT DUPLICATES FROM lt_shortage COMPARING bill_doc_no.

-   IF lt_shortage IS NOT INITIAL.

-    SELECT vbeln

-           inco1

-           vtweg

-           spart

-      FROM vbrk CLIENT SPECIFIED

-      INTO TABLE lt_vbrk

-      FOR ALL ENTRIES IN lt_shortage

-      WHERE mandt = sy-mandt

-      AND   vbeln = lt_shortage-bill_doc_no.

-    IF sy-subrc EQ 0.

-      SORT lt_vbrk BY vbeln.

-    ENDIF.

-   ENDIF.

-   REFRESH lt_shortage.

```{=html}
<!-- -->
```
    lt_shortage = gt_zsce_shortage_gt.
    SORT lt_shortage BY vbeln.
    DELETE lt_shortage WHERE vbeln IS INITIAL.
    DELETE ADJACENT DUPLICATES FROM lt_shortage COMPARING vbeln.
    IF lt_shortage IS NOT INITIAL.
      SELECT vbeln
        FROM likp
        INTO TABLE lt_likp
        FOR ALL ENTRIES IN lt_shortage
        WHERE vbeln = lt_shortage-vbeln.
      IF sy-subrc = 0.
        lt_likp_t = lt_likp.
        SORT lt_likp_t BY vbeln.
        DELETE lt_likp_t WHERE vbeln IS INITIAL.
        DELETE ADJACENT DUPLICATES FROM lt_likp_t COMPARING vbeln.
        IF lt_likp_t IS NOT INITIAL.
          SELECT vbeln  posnr vgbel
          FROM lips
          INTO TABLE lt_lips
          FOR ALL ENTRIES IN lt_likp_t
          WHERE vbeln = lt_likp_t-vbeln.
          IF sy-subrc = 0.
            " SO data is no longer required hence commenting select query

\*\* lt_lips_t = lt_lips. \*\* SORT lt_lips_t BY vgbel. \*\* DELETE
lt_lips_t WHERE vgbel IS INITIAL. \*\* DELETE ADJACENT DUPLICATES FROM
lt_lips_t COMPARING vgbel. \*\* IF lt_lips_t IS NOT INITIAL. \*\* SELECT
vbeln posnr vgbel \*\* FROM vbap \*\* INTO TABLE lt_vbap \*\* FOR ALL
ENTRIES IN lt_lips_t \*\* WHERE vbeln = lt_lips_t-vgbel. \*\* IF
sy-subrc = 0. \*\* SORT lt_vbap BY vbeln. \*\* ENDIF. \*\* ENDIF. ENDIF.
ENDIF. ENDIF. ENDIF. " EOA

    IF s_mfgrp[] IS NOT INITIAL.
      CALL METHOD lcl_road_sr=>filter_shipment.
      IF gt_zsce_shortage_gt IS INITIAL.
        MESSAGE 'No data found for given query'(023) TYPE 'S' DISPLAY LIKE 'E'. "#EC NOTEXT

-      LEAVE TO SCREEN SY-DYNNR.

-      RETURN.
          CLEAR:gv_flg. gv_flg = 'X'.
          EXIT.
        ENDIF.

    ENDIF. "As discussed with FTM(Dipankar) changes commented on
    31-10-2019"may be require in later "added by NUM_005 (Trupti) on
    10-09-2019 \*\*\* DATA: lt_ld_cust TYPE TABLE OF zsce_ld_cc_cust,
    \*\*\* lw_ld_cust TYPE zsce_ld_cc_cust. \*\*\* IF p_petc IS NOT
    INITIAL \*\*\* AND p_rsr_o IS NOT INITIAL \*\*\* AND p_rcust IS NOT
    INITIAL. \*\*\*\* IF s_vtweg IS NOT INITIAL OR s_spart IS NOT
    INITIAL. \*\*\* SELECT \* FROM zsce_ld_cc_cust CLIENT SPECIFIED
    \*\*\* INTO TABLE lt_ld_cust \*\*\* WHERE mandt = sy-mandt \*\*\*
    AND distchnl IN s_vtweg \*\*\* AND div IN s_spart \*\*\* AND bukrs
    EQ 'RIL'. \*\*\* IF sy-subrc NE 0. \*\*\* CLEAR lt_ld_cust. \*\*\*
    ENDIF. \*\*\*\* ENDIF. \*\*\* ENDIF. *** *** IF p_petc IS NOT
    INITIAL \*\*\* AND p_rsr_o IS NOT INITIAL \*\*\* AND p_fcust IS NOT
    INITIAL. \*\*\*\* IF s_vtweg IS NOT INITIAL OR s_spart IS NOT
    INITIAL. \*\*\* SELECT \* FROM zsce_ld_cc_cust CLIENT SPECIFIED
    \*\*\* INTO TABLE lt_ld_cust \*\*\* WHERE mandt = sy-mandt \*\*\*
    AND distchnl IN s_vtweg \*\*\* AND div IN s_spart \*\*\* AND bukrs
    EQ 'FCPL'. \*\*\* IF sy-subrc NE 0. \*\*\* CLEAR lt_ld_cust. \*\*\*
    ENDIF. \*\*\*\* ENDIF. \*\*\* ENDIF."end on 10-09-2019 "end of
    comment on 31-10-2019 SORT lt_lips BY vbeln. SORT lt_likp BY
    vbeln."@ Preparing final table for output LOOP AT
    gt_zsce_shortage_gt INTO lw_shortage.

        READ TABLE lt_likp INTO lw_likp WITH KEY vbeln = lw_shortage-vbeln BINARY SEARCH.
        IF sy-subrc = 0.
          READ TABLE lt_lips INTO lw_lips WITH KEY vbeln = lw_likp-vbeln BINARY SEARCH.
          IF sy-subrc = 0.
            "No Need to check only SO, Allow all records

    \*\* READ TABLE lt_vbap INTO lw_vbap WITH KEY vbeln = lw_lips-vgbel
    BINARY SEARCH. \*\* IF sy-subrc \<\> 0. \*\* CLEAR lw_final. \*\*
    CONTINUE. \*\* ENDIF. ELSE. CLEAR lw_final. CONTINUE. ENDIF. ELSE.
    CLEAR lw_final. CONTINUE. ENDIF. " EOA

        IF p_rcust EQ abap_true.

          READ TABLE lt_vbrk INTO lw_vbrk WITH KEY vbeln = lw_shortage-bill_doc_no BINARY SEARCH.
          IF sy-subrc EQ 0 AND lw_vbrk-inco1 NE 'FRB'.
            lw_final-incoterm = lw_vbrk-inco1.
            lw_final-spart = lw_vbrk-spart.

-        lw_final-spart = lw_vbrk-spart.
            lw_final-vtweg = lw_vbrk-vtweg.

            READ TABLE lt_kna1 INTO lw_kna1 WITH KEY kunnr = lw_vbrk-kunrg BINARY SEARCH.
            IF sy-subrc = 0.
              lw_final-kunrg = lw_kna1-kunnr.
              lw_final-name1 = lw_kna1-name1.
            ENDIF.

          ELSE.
            CLEAR: lw_final, lw_shortage.
            CONTINUE.
          ENDIF.
        ELSEIF p_fcust EQ abap_true.
          READ TABLE lt_vbrk INTO lw_vbrk WITH KEY vbeln = lw_shortage-bill_doc_no BINARY SEARCH.
          IF sy-subrc EQ 0 AND lw_vbrk-inco1 EQ 'FRB'.
            lw_final-incoterm = lw_vbrk-inco1.
            lw_final-spart = lw_vbrk-spart.
            lw_final-vtweg = lw_vbrk-vtweg.

            READ TABLE lt_kna1 INTO lw_kna1 WITH KEY kunnr = lw_vbrk-kunrg BINARY SEARCH.
            IF sy-subrc = 0.
              lw_final-kunrg = lw_kna1-kunnr.
              lw_final-name1 = lw_kna1-name1.
            ENDIF.

          ELSE.
            CLEAR: lw_final, lw_shortage.
            CONTINUE.
          ENDIF.
        ENDIF.


        MOVE-CORRESPONDING lw_shortage TO lw_final.

        lw_final-app_cust_amt = lw_final-cust_credit_amt.

-    lw_final-spart = s_spart-low.

-    lw_final-vtweg = s_vtweg-low.
        READ TABLE lt_bkpf INTO lw_bkpf WITH KEY xblnr = lw_shortage-invoice1 BINARY SEARCH.
        IF sy-subrc EQ 0.
          lw_final-account_doc1 = lw_bkpf-belnr.
        ENDIF.

        READ TABLE lt_bkpf INTO lw_bkpf WITH KEY xblnr = lw_shortage-invoice2 BINARY SEARCH.
        IF sy-subrc EQ 0.
          lw_final-account_doc2 = lw_bkpf-belnr.
        ENDIF.

        READ TABLE lt_bkpf INTO lw_bkpf WITH KEY xblnr = lw_shortage-fcpl_by_ril BINARY SEARCH.
        IF sy-subrc EQ 0.
          lw_final-account_doc3 = lw_bkpf-belnr.
        ENDIF.

        APPEND lw_final TO gt_final.
        CLEAR :lw_final, lw_bkpf,lw_shortage.

    ENDLOOP. "As discussed with FTM(Dipankar) changes commented on
    31-10-2019"may be require in later "added by NUM_005 (Trupti) on
    10-09-2019 \*\*\* TYPES: BEGIN OF lty_ldcust, \*\*\* vtweg TYPE
    vtweg, \*\*\* spart TYPE spart, \*\*\* kschl TYPE kschl, \*\*\* END
    OF lty_ldcust. \*\*\* DATA: lt_ldcust TYPE TABLE OF lty_ldcust,
    \*\*\* lw_ldcust TYPE lty_ldcust. \*\*\* IF p_petc IS NOT INITIAL
    \*\*\* AND p_rsr_o IS NOT INITIAL. *** *** IF p_rcust IS NOT INITIAL
    OR p_fcust IS NOT INITIAL. \*\*\*\* IF s_vtweg IS NOT INITIAL OR
    s_spart IS NOT INITIAL. \*\*\* LOOP AT lt_ld_cust INTO lw_ld_cust.
    \*\*\* lw_ldcust-vtweg = lw_ld_cust-distchnl. \*\*\* lw_ldcust-spart
    = lw_ld_cust-div. \*\*\* IF lw_ld_cust-cnd1 IS NOT INITIAL. \*\*\*
    lw_ldcust-kschl = lw_ld_cust-cnd1. \*\*\* APPEND lw_ldcust TO
    lt_ldcust. \*\*\* CLEAR lw_ldcust-kschl. \*\*\* ENDIF. *** *** IF
    lw_ld_cust-cnd2 IS NOT INITIAL. \*\*\* lw_ldcust-kschl =
    lw_ld_cust-cnd2. \*\*\* APPEND lw_ldcust TO lt_ldcust. \*\*\* CLEAR
    lw_ldcust-kschl. \*\*\* ENDIF. *** *** IF lw_ld_cust-cnd3 IS NOT
    INITIAL. \*\*\* lw_ldcust-kschl = lw_ld_cust-cnd3. \*\*\* APPEND
    lw_ldcust TO lt_ldcust. \*\*\* CLEAR lw_ldcust-kschl. \*\*\* ENDIF.
    *** *** IF lw_ld_cust-cnd4 IS NOT INITIAL. \*\*\* lw_ldcust-kschl =
    lw_ld_cust-cnd4. \*\*\* APPEND lw_ldcust TO lt_ldcust. \*\*\* CLEAR
    lw_ldcust-kschl. \*\*\* ENDIF. *** *** IF lw_ld_cust-cnd5 IS NOT
    INITIAL. \*\*\* lw_ldcust-kschl = lw_ld_cust-cnd5. \*\*\* APPEND
    lw_ldcust TO lt_ldcust. \*\*\* CLEAR lw_ldcust-kschl. \*\*\* ENDIF.
    *** *** IF lw_ld_cust-cnd6 IS NOT INITIAL. \*\*\* lw_ldcust-kschl =
    lw_ld_cust-cnd6. \*\*\* APPEND lw_ldcust TO lt_ldcust. \*\*\* CLEAR
    lw_ldcust-kschl. \*\*\* ENDIF. *** *** IF lw_ld_cust-cnd7 IS NOT
    INITIAL. \*\*\* lw_ldcust-kschl = lw_ld_cust-cnd7. \*\*\* APPEND
    lw_ldcust TO lt_ldcust. \*\*\* CLEAR lw_ldcust-kschl. \*\*\* ENDIF.
    *** *** IF lw_ld_cust-cnd8 IS NOT INITIAL. \*\*\* lw_ldcust-kschl =
    lw_ld_cust-cnd8. \*\*\* APPEND lw_ldcust TO lt_ldcust. \*\*\* CLEAR
    lw_ldcust-kschl. \*\*\* ENDIF. *** *** IF lw_ld_cust-cnd9 IS NOT
    INITIAL. \*\*\* lw_ldcust-kschl = lw_ld_cust-cnd9. \*\*\* APPEND
    lw_ldcust TO lt_ldcust. \*\*\* CLEAR lw_ldcust-kschl. \*\*\* ENDIF.
    *** *** IF lw_ld_cust-cnd10 IS NOT INITIAL. \*\*\* lw_ldcust-kschl =
    lw_ld_cust-cnd10. \*\*\* APPEND lw_ldcust TO lt_ldcust. \*\*\* CLEAR
    lw_ldcust-kschl. \*\*\* ENDIF. *** *** ENDLOOP. *** *** SORT
    lt_ldcust BY vtweg spart kschl. \*\*\* DELETE ADJACENT DUPLICATES
    FROM lt_ldcust COMPARING vtweg spart kschl. \*\*\* FIELD-SYMBOLS
    `<lfs_final_cust>`{=html} TYPE lty_final. *** *** LOOP AT gt_final
    ASSIGNING `<lfs_final_cust>`{=html}. \*\*\* READ TABLE lt_ldcust
    INTO lw_ldcust \*\*\* WITH KEY vtweg =
    `<lfs_final_cust>`{=html}-vtweg \*\*\* spart =
    `<lfs_final_cust>`{=html}-spart \*\*\* kschl =
    `<lfs_final_cust>`{=html}-chrg_code BINARY SEARCH. \*\*\* IF
    sy-subrc NE 0. \*\*\* `<lfs_final_cust>`{=html}-chrg_code = 'X'.
    \*\*\* ENDIF. \*\*\* ENDLOOP. \*\*\* DELETE gt_final WHERE chrg_code
    EQ 'X'. \*\*\*\* ENDIF. \*\*\* ENDIF. \*\*\* ENDIF." end on
    10-09-2019 "end of comment on 31-10-2019

    REFRESH: gt_zsce_shortage_gt, lt_bkpf.

    IF gt_final\[\] IS NOT INITIAL.

        CLEAR:gt_final_temp.
        gt_final_temp = gt_final.
        SORT gt_final_temp BY chrg_code.
        DELETE gt_final_temp WHERE chrg_code IS INITIAL.
        DELETE ADJACENT DUPLICATES FROM gt_final_temp COMPARING chrg_code.

        IF  gt_final_temp  IS NOT INITIAL.

          SELECT spras
                 kvewe
                 kappl
                 kschl
                 vtext
                 FROM t685t
                 INTO TABLE gt_t685t
                 FOR ALL ENTRIES IN gt_final_temp
                 WHERE  spras = sy-langu
                 AND  kvewe = 'A'
                 AND  kappl = 'F'
                 AND  kschl = gt_final_temp-chrg_code.
          IF sy-subrc = 0.
            SORT  gt_t685t BY  kschl.
          ENDIF.

          SELECT  name
                  numb
                  kschl
                  remarks
                  FROM zlog_stlmntvr
                  INTO TABLE gt_cond_desc
                  WHERE name = 'ZSCE_LD_CONDITIONS_DESC'
                  AND   active = abap_true.
          IF sy-subrc = 0.
            SORT gt_cond_desc BY kschl.
          ENDIF.
        ENDIF.

    ENDIF.

    LOOP AT gt_final ASSIGNING `<lfs_final>`{=html}. READ TABLE gt_t685t
    INTO gw_t685t WITH KEY kschl = `<lfs_final>`{=html}-chrg_code BINARY
    SEARCH. IF sy-subrc = 0. `<lfs_final>`{=html}-vtext =
    gw_t685t-vtext. ELSE. READ TABLE gt_cond_desc INTO gw_cond_desc WITH
    KEY kschl = `<lfs_final>`{=html}-chrg_code BINARY SEARCH. IF
    sy-subrc = 0. `<lfs_final>`{=html}-vtext = gw_cond_desc-remarks.
    ENDIF. ENDIF. CLEAR:lw_final. ENDLOOP.

    IF gt_final\[\] IS INITIAL. MESSAGE 'No data found'(022) TYPE 'S'
    DISPLAY LIKE 'E'. "#EC NOTEXT CLEAR:gv_flg. gv_flg = 'X'. EXIT.
    ENDIF.

    ENDMETHOD. "road_ril_to_cust_fetch_Data METHOD
    road_ril_to_cust_qwik_data.

    TYPES: BEGIN OF lty_bkpf, bukrs TYPE bukrs, belnr TYPE belnr_d,
    gjahr TYPE gjahr, xblnr TYPE xblnr1, END OF lty_bkpf,

             BEGIN OF lty_vbrk,
             vbeln TYPE vbeln_vf,
             vtweg TYPE vtweg,
             inco1 TYPE inco1,
             kunrg TYPE kunrg,
             spart TYPE spart,
             END OF lty_vbrk,

             BEGIN OF lty_lips,
             vbeln TYPE vbeln_vl,
             posnr TYPE posnr_vl,
             vgbel TYPE vgbel,

-         vbtyv TYPE vbtyp,
             END OF lty_lips,

             BEGIN OF lty_kna1,
               kunnr TYPE kunnr,
               name1 TYPE name1_gp,
             END OF   lty_kna1,


             BEGIN OF lty_likp,
               vbeln TYPE vbeln,
             END OF   lty_likp.

    DATA: lw_shortage TYPE zsce_shortage_gt, lw_final TYPE lty_final,
    lt_lips TYPE TABLE OF lty_lips, \*\* lt_vbap TYPE TABLE OF lty_lips,
    \*\* lw_vbap TYPE lty_lips, lt_lips_t TYPE TABLE OF lty_lips,
    lw_lips TYPE lty_lips, lt_shortage TYPE TABLE OF zsce_shortage_gt,
    lt_likp TYPE TABLE OF lty_likp, lw_likp TYPE lty_likp, lt_likp_t
    TYPE TABLE OF lty_likp, lt_vbrk TYPE TABLE OF lty_vbrk, lt_vbrk_t
    TYPE TABLE OF lty_vbrk, lw_vbrk TYPE lty_vbrk, lt_kna1 TYPE TABLE OF
    lty_kna1, lt_kna1_t TYPE TABLE OF lty_kna1, lw_kna1 TYPE lty_kna1,
    lt_xblnr TYPE TABLE OF xblnr1, lt_bkpf TYPE TABLE OF lty_bkpf,
    lw_bkpf TYPE lty_bkpf, lt_billno TYPE STANDARD TABLE OF
    zscme_billno_s, lw_billno TYPE zscme_billno_s, lw_dest TYPE char70,
    lt_chrg_code TYPE RANGE OF kschl, lw_chrg_code LIKE LINE OF
    lt_chrg_code.

    CONSTANTS: lc_qwik_name TYPE rvari_vnam VALUE
    'ZSCM_QWIK_CROSSSERVEER_LD_RFC'.

    FIELD-SYMBOLS:`<lfs_dcpi>`{=html} LIKE LINE OF s_dcpi.

    REFRESH: gt_zsce_shortage_gt, gt_final.

    IF s_date\[\] IS INITIAL. MESSAGE 'Date should not be initial'(021)
    TYPE 'S' DISPLAY LIKE 'E'. "#EC NOTEXT

-    LEAVE TO SCREEN SY-DYNNR.

-    RETURN.
        CLEAR:gv_flg. gv_flg = 'X'.
        EXIT.

    ENDIF.

    LOOP AT s_dcpi ASSIGNING `<lfs_dcpi>`{=html}. CALL FUNCTION
    'CONVERSION_EXIT_ALPHA_INPUT' EXPORTING input =
    `<lfs_dcpi>`{=html}-low IMPORTING output = `<lfs_dcpi>`{=html}-low.
    ENDLOOP.

    REFRESH gt_zsce_shortage_gt.

    IF p_petc = abap_true. IF p_rsr_o = 'X'. SELECT \* FROM
    zsce_shortage_gt CLIENT SPECIFIED INTO TABLE gt_zsce_shortage_gt
    WHERE mandt = sy-mandt AND bill_doc_no IN s_dcpi AND ro_outdate IN
    s_date AND scrtype IN ('OBRO',' '). ELSEIF p_rsr_i = abap_true.
    SELECT \* FROM zsce_shortage_gt CLIENT SPECIFIED INTO TABLE
    gt_zsce_shortage_gt WHERE mandt = sy-mandt AND bill_doc_no IN s_dcpi
    AND ro_outdate IN s_date AND scrtype = 'INRO'. ELSE. SELECT \* FROM
    zsce_shortage_gt CLIENT SPECIFIED INTO TABLE gt_zsce_shortage_gt
    WHERE mandt = sy-mandt AND bill_doc_no IN s_dcpi AND ro_outdate IN
    s_date. ENDIF. ELSE. SELECT \* FROM zsce_shortage_gt CLIENT
    SPECIFIED INTO TABLE gt_zsce_shortage_gt WHERE mandt = sy-mandt AND
    bill_doc_no IN s_dcpi AND ro_outdate IN s_date. ENDIF.

    IF sy-subrc EQ 0. IF p_cgr = abap_true. lw_chrg_code-sign = 'I'.
    lw_chrg_code-option = 'EQ'. lw_chrg_code-low = 'YGAS'. APPEND
    lw_chrg_code TO lt_chrg_code. CLEAR : lw_chrg_code-low.
    lw_chrg_code-low = 'YRAR'. APPEND lw_chrg_code TO lt_chrg_code.
    CLEAR : lw_chrg_code.

-      DELETE gt_zsce_shortage_gt  WHERE chrg_code NE 'YGAS'.
          DELETE gt_zsce_shortage_gt  WHERE chrg_code NOT IN lt_chrg_code.
          IF gt_zsce_shortage_gt IS INITIAL.
            MESSAGE 'No data found'(022) TYPE 'S' DISPLAY LIKE 'E'.
            CLEAR:gv_flg. gv_flg = 'X'.
            EXIT.
          ENDIF.
        ENDIF.

        "ADDED BY P10068208 CD 8053208 TR  RD2K9A3BNU
        IF p_ubil = abap_true.
          DELETE gt_zsce_shortage_gt  WHERE chrg_code NE 'YUNB'.
          IF gt_zsce_shortage_gt IS INITIAL.
            MESSAGE 'No data found'(022) TYPE 'S' DISPLAY LIKE 'E'.
            CLEAR:gv_flg. gv_flg = 'X'.
            EXIT.
          ENDIF.
        ENDIF.
        "ADDED BY P10068208 CD 8053208 TR  RD2K9A3BNU
        "ADDED BY Rahul Lal CD 8053208 TR  RD2K9A3BNU
        IF p_rsr_o = abap_true OR p_rsr_i = abap_true.
          DELETE gt_zsce_shortage_gt  WHERE chrg_code EQ 'YUNB'.
          DELETE gt_zsce_shortage_gt  WHERE chrg_code EQ 'YGAS'.
          DELETE gt_zsce_shortage_gt  WHERE chrg_code EQ 'YRAR'.
          IF gt_zsce_shortage_gt IS INITIAL.
            MESSAGE 'No data found'(022) TYPE 'S' DISPLAY LIKE 'E'.
            CLEAR:gv_flg. gv_flg = 'X'.
            EXIT.
          ENDIF.
        ENDIF.
        "ADDED BY Rahul Lal CD 8053208 TR  RD2K9A3BNU
        SORT gt_zsce_shortage_gt BY bill_doc_no.

    ELSE. MESSAGE 'No data found for given query'(023) TYPE 'S' DISPLAY
    LIKE 'E'. "#EC NOTEXT

-    LEAVE TO SCREEN SY-DYNNR.
        CLEAR:gv_flg. gv_flg = 'X'.
        EXIT.

    ENDIF.

    LOOP AT gt_zsce_shortage_gt INTO lw_shortage. IF
    lw_shortage-invoice1 IS NOT INITIAL. APPEND lw_shortage-invoice1 TO
    lt_xblnr. ENDIF.

        IF lw_shortage-invoice2 IS NOT INITIAL.
          APPEND lw_shortage-invoice2 TO lt_xblnr.
        ENDIF.

        IF lw_shortage-fcpl_by_ril IS NOT INITIAL.
          APPEND lw_shortage-fcpl_by_ril TO lt_xblnr.
        ENDIF.

    ENDLOOP.

    "@ Fetching accounting no. based on invoice no. SORT lt_xblnr BY
    table_line. DELETE lt_xblnr WHERE table_line IS INITIAL. DELETE
    ADJACENT DUPLICATES FROM lt_xblnr COMPARING table_line. IF lt_xblnr
    IS NOT INITIAL. SELECT bukrs belnr gjahr xblnr FROM bkpf CLIENT
    SPECIFIED INTO TABLE lt_bkpf FOR ALL ENTRIES IN lt_xblnr WHERE mandt
    = sy-mandt AND xblnr = lt_xblnr-table_line AND blart IN
    ('RV','DW')." 'AV' IF sy-subrc EQ 0. SORT lt_bkpf BY xblnr. ENDIF.
    ENDIF. CLEAR: gt_xblnr. gt_xblnr\[\] = lt_xblnr\[\]. REFRESH
    lt_xblnr.

    SELECT SINGLE remarks FROM zlog_stlmntvr CLIENT SPECIFIED INTO
    lw_dest WHERE mandt = sy-mandt AND name = lc_qwik_name AND kschl =
    'H' AND active = abap_true.. IF sy-subrc \<\> 0. CLEAR:lw_dest.
    ENDIF. """added by Rahul Lal CD 8050847 IF gw_qwik_flg EQ abap_true.

        REFRESH lt_shortage.
        lt_shortage = gt_zsce_shortage_gt.
        DELETE lt_shortage WHERE bill_doc_no IS INITIAL.
        DELETE ADJACENT DUPLICATES FROM lt_shortage COMPARING bill_doc_no.
        IF lt_shortage IS NOT INITIAL.
          LOOP AT lt_shortage INTO  lw_shortage.
            lw_billno-bill_doc_no = lw_shortage-bill_doc_no.
            APPEND lw_billno-bill_doc_no TO lt_billno.
            CLEAR:lw_billno.
          ENDLOOP.
        ENDIF.

        IF lt_billno IS NOT INITIAL.
          CALL FUNCTION 'Z_SCME_GET_VBRK_DATA' DESTINATION lw_dest
            EXPORTING
              it_billno = lt_billno
            IMPORTING
              et_vbrk2  = lt_vbrk.
        ENDIF.
        SORT lt_vbrk BY vbeln.
        IF s_vtweg IS NOT INITIAL AND s_spart IS NOT INITIAL.
          DELETE lt_vbrk WHERE vtweg NOT IN s_vtweg.
          DELETE lt_vbrk WHERE spart NOT IN s_spart.
        ELSEIF s_vtweg IS NOT INITIAL AND s_spart IS INITIAL.
          DELETE lt_vbrk WHERE vtweg NOT IN s_vtweg.
        ELSEIF s_vtweg IS INITIAL AND s_spart IS NOT INITIAL.
          DELETE lt_vbrk WHERE spart NOT IN s_spart.
        ENDIF.
        LOOP AT gt_zsce_shortage_gt INTO gw_zsce_shortage_gt.
          READ TABLE lt_vbrk INTO lw_vbrk WITH KEY vbeln = gw_zsce_shortage_gt-bill_doc_no BINARY SEARCH.
          IF sy-subrc <> 0.
            DELETE gt_zsce_shortage_gt WHERE bill_doc_no = gw_zsce_shortage_gt-bill_doc_no.
          ENDIF.
        ENDLOOP.

    ELSE. """added by Rahul Lal CD 8050847 IF s_vtweg IS NOT INITIAL AND
    s_spart IS NOT INITIAL."@ fetch incoterm REFRESH lt_shortage.
    lt_shortage = gt_zsce_shortage_gt. SORT lt_shortage BY bill_doc_no.
    DELETE lt_shortage WHERE bill_doc_no IS INITIAL. DELETE ADJACENT
    DUPLICATES FROM lt_shortage COMPARING bill_doc_no. IF lt_shortage IS
    NOT INITIAL. SELECT vbeln vtweg inco1 kunrg spart FROM vbrk CLIENT
    SPECIFIED INTO TABLE lt_vbrk FOR ALL ENTRIES IN lt_shortage WHERE
    mandt = sy-mandt AND vbeln = lt_shortage-bill_doc_no AND vtweg IN
    s_vtweg AND spart IN s_spart. IF sy-subrc EQ 0. SORT lt_vbrk BY
    vbeln vtweg spart.

            ENDIF.
          ENDIF.
          REFRESH lt_shortage.
        ELSEIF s_vtweg IS NOT INITIAL AND s_spart IS INITIAL.
          "@ fetch incoterm
          REFRESH lt_shortage.
          lt_shortage = gt_zsce_shortage_gt.
          SORT lt_shortage BY bill_doc_no.
          DELETE lt_shortage WHERE bill_doc_no IS INITIAL.
          DELETE ADJACENT DUPLICATES FROM lt_shortage COMPARING bill_doc_no.
          IF lt_shortage IS NOT INITIAL.
            SELECT vbeln
                   vtweg
                   inco1
                   kunrg
                   spart
              FROM vbrk CLIENT SPECIFIED
              INTO TABLE lt_vbrk
              FOR ALL ENTRIES IN lt_shortage
              WHERE mandt = sy-mandt
              AND   vbeln = lt_shortage-bill_doc_no
              AND   vtweg IN s_vtweg.
            IF sy-subrc EQ 0.
              SORT lt_vbrk BY vbeln vtweg.
            ENDIF.
          ENDIF.
          REFRESH lt_shortage.
        ELSEIF s_vtweg IS INITIAL AND s_spart IS NOT INITIAL.
          "@ fetch incoterm
          REFRESH lt_shortage.
          lt_shortage = gt_zsce_shortage_gt.
          SORT lt_shortage BY bill_doc_no.
          DELETE lt_shortage WHERE bill_doc_no IS INITIAL.
          DELETE ADJACENT DUPLICATES FROM lt_shortage COMPARING bill_doc_no.
          IF lt_shortage IS NOT INITIAL.
            SELECT vbeln
                   vtweg
                   inco1
                   kunrg
                   spart
              FROM vbrk CLIENT SPECIFIED
              INTO TABLE lt_vbrk
              FOR ALL ENTRIES IN lt_shortage
              WHERE mandt = sy-mandt
              AND   vbeln = lt_shortage-bill_doc_no
              AND   spart IN s_spart.
            IF sy-subrc EQ 0.
              SORT lt_vbrk BY vbeln spart.
            ENDIF.
          ENDIF.
          REFRESH lt_shortage.
        ELSEIF s_vtweg IS INITIAL AND s_vtweg IS INITIAL.
          REFRESH lt_shortage.
          lt_shortage = gt_zsce_shortage_gt.
          SORT lt_shortage BY bill_doc_no.
          DELETE lt_shortage WHERE bill_doc_no IS INITIAL.
          DELETE ADJACENT DUPLICATES FROM lt_shortage COMPARING bill_doc_no.
          IF lt_shortage IS NOT INITIAL.
            SELECT vbeln
                   vtweg
                   inco1
                   kunrg
                   spart
              FROM vbrk CLIENT SPECIFIED
              INTO TABLE lt_vbrk
              FOR ALL ENTRIES IN lt_shortage
              WHERE mandt = sy-mandt
              AND   vbeln = lt_shortage-bill_doc_no.
            IF sy-subrc EQ 0.
              SORT lt_vbrk BY vbeln.
            ENDIF.
          ENDIF.
          REFRESH lt_shortage.
        ENDIF.

    ENDIF.

    lt_vbrk_t = lt_vbrk. SORT lt_vbrk_t BY kunrg. DELETE lt_vbrk_t WHERE
    kunrg IS INITIAL. DELETE ADJACENT DUPLICATES FROM lt_vbrk_t
    COMPARING kunrg. IF lt_vbrk_t IS NOT INITIAL. SELECT kunnr name1
    FROM kna1 INTO TABLE lt_kna1 FOR ALL ENTRIES IN lt_vbrk_t WHERE
    kunnr = lt_vbrk_t-kunrg. IF sy-subrc = 0. SORT lt_kna1 BY kunnr.
    ENDIF. ENDIF.

    "@ fetch incoterm CLEAR:gt_tknum,gt_data,gt_tknum_scr. LOOP AT
    gt_zsce_shortage_gt INTO gw_zsce_shortage_gt. gw_tknum =
    gw_zsce_shortage_gt-tknum. APPEND gw_tknum TO gt_tknum.

        gw_tknum_scr-tknum = gw_zsce_shortage_gt-tknum.
        gw_tknum_scr-scrtype = gw_zsce_shortage_gt-scrtype.
        APPEND gw_tknum_scr TO  gt_tknum_scr.
        CLEAR:gw_tknum,gw_zsce_shortage_gt,gw_tknum_scr.

    ENDLOOP.

    CLEAR:gt_bkpf. IF gt_tknum IS NOT INITIAL.
    lcl_road_sr=\>get_crosserver_data( ). ENDIF.

-   REFRESH lt_shortage.

-   lt_shortage = gt_zsce_shortage_gt.

-   SORT lt_shortage BY bill_doc_no.

-   DELETE lt_shortage WHERE bill_doc_no IS INITIAL.

-   DELETE ADJACENT DUPLICATES FROM lt_shortage COMPARING bill_doc_no.

-   IF lt_shortage IS NOT INITIAL.

-    SELECT vbeln

-           inco1

-           vtweg

-           spart

-      FROM vbrk CLIENT SPECIFIED

-      INTO TABLE lt_vbrk

-      FOR ALL ENTRIES IN lt_shortage

-      WHERE mandt = sy-mandt

-      AND   vbeln = lt_shortage-bill_doc_no.

-    IF sy-subrc EQ 0.

-      SORT lt_vbrk BY vbeln.

-    ENDIF.

-   ENDIF.

-   REFRESH lt_shortage.

```{=html}
<!-- -->
```
    lt_shortage = gt_zsce_shortage_gt.
    SORT lt_shortage BY vbeln.
    DELETE lt_shortage WHERE vbeln IS INITIAL.
    DELETE ADJACENT DUPLICATES FROM lt_shortage COMPARING vbeln.
    IF lt_shortage IS NOT INITIAL.
      SELECT vbeln
        FROM likp
        INTO TABLE lt_likp
        FOR ALL ENTRIES IN lt_shortage
        WHERE vbeln = lt_shortage-vbeln.
      IF sy-subrc = 0.
        lt_likp_t = lt_likp.
        SORT lt_likp_t BY vbeln.
        DELETE lt_likp_t WHERE vbeln IS INITIAL.
        DELETE ADJACENT DUPLICATES FROM lt_likp_t COMPARING vbeln.
        IF lt_likp_t IS NOT INITIAL.
          SELECT vbeln  posnr vgbel
          FROM lips
          INTO TABLE lt_lips
          FOR ALL ENTRIES IN lt_likp_t
          WHERE vbeln = lt_likp_t-vbeln.
          IF sy-subrc = 0.
            " SO data is no longer required hence commenting select query

\*\* lt_lips_t = lt_lips. \*\* SORT lt_lips_t BY vgbel. \*\* DELETE
lt_lips_t WHERE vgbel IS INITIAL. \*\* DELETE ADJACENT DUPLICATES FROM
lt_lips_t COMPARING vgbel. \*\* IF lt_lips_t IS NOT INITIAL. \*\* SELECT
vbeln posnr vgbel \*\* FROM vbap \*\* INTO TABLE lt_vbap \*\* FOR ALL
ENTRIES IN lt_lips_t \*\* WHERE vbeln = lt_lips_t-vgbel. \*\* IF
sy-subrc = 0. \*\* SORT lt_vbap BY vbeln. \*\* ENDIF. \*\* ENDIF. ENDIF.
ENDIF. ENDIF. ENDIF. " EOA

    IF s_mfgrp[] IS NOT INITIAL.
      CALL METHOD lcl_road_sr=>filter_qwik_shipment.
      IF gt_zsce_shortage_gt IS INITIAL.
        MESSAGE 'No data found for given query'(023) TYPE 'S' DISPLAY LIKE 'E'. "#EC NOTEXT

-      LEAVE TO SCREEN SY-DYNNR.

-      RETURN.
          CLEAR:gv_flg. gv_flg = 'X'.
          EXIT.
        ENDIF.

    ENDIF. "As discussed with FTM(Dipankar) changes commented on
    31-10-2019"may be require in later "added by NUM_005 (Trupti) on
    10-09-2019 \*\*\* DATA: lt_ld_cust TYPE TABLE OF zsce_ld_cc_cust,
    \*\*\* lw_ld_cust TYPE zsce_ld_cc_cust. \*\*\* IF p_petc IS NOT
    INITIAL \*\*\* AND p_rsr_o IS NOT INITIAL \*\*\* AND p_rcust IS NOT
    INITIAL. \*\*\*\* IF s_vtweg IS NOT INITIAL OR s_spart IS NOT
    INITIAL. \*\*\* SELECT \* FROM zsce_ld_cc_cust CLIENT SPECIFIED
    \*\*\* INTO TABLE lt_ld_cust \*\*\* WHERE mandt = sy-mandt \*\*\*
    AND distchnl IN s_vtweg \*\*\* AND div IN s_spart \*\*\* AND bukrs
    EQ 'RIL'. \*\*\* IF sy-subrc NE 0. \*\*\* CLEAR lt_ld_cust. \*\*\*
    ENDIF. \*\*\*\* ENDIF. \*\*\* ENDIF. *** *** IF p_petc IS NOT
    INITIAL \*\*\* AND p_rsr_o IS NOT INITIAL \*\*\* AND p_fcust IS NOT
    INITIAL. \*\*\*\* IF s_vtweg IS NOT INITIAL OR s_spart IS NOT
    INITIAL. \*\*\* SELECT \* FROM zsce_ld_cc_cust CLIENT SPECIFIED
    \*\*\* INTO TABLE lt_ld_cust \*\*\* WHERE mandt = sy-mandt \*\*\*
    AND distchnl IN s_vtweg \*\*\* AND div IN s_spart \*\*\* AND bukrs
    EQ 'FCPL'. \*\*\* IF sy-subrc NE 0. \*\*\* CLEAR lt_ld_cust. \*\*\*
    ENDIF. \*\*\*\* ENDIF. \*\*\* ENDIF."end on 10-09-2019 "end of
    comment on 31-10-2019 SORT lt_lips BY vbeln. SORT lt_likp BY vbeln.
    SORT gt_data BY tknum. gt_data_tmp = gt_data. SORT gt_data_tmp BY
    tknum vbeln. SORT gt_bkpf BY xblnr."cross server data "@ Preparing
    final table for output LOOP AT gt_zsce_shortage_gt INTO lw_shortage.

        READ TABLE gt_data INTO gw_data WITH KEY tknum = lw_shortage-tknum BINARY SEARCH.
        IF sy-subrc = 0.

-      READ TABLE lt_lips INTO lw_lips WITH KEY vbeln = lw_likp-vbeln BINARY SEARCH.

-      IF sy-subrc = 0.

-        "No Need to check only SO, Allow all records

    \*\*\* READ TABLE lt_vbap INTO lw_vbap WITH KEY vbeln =
    lw_lips-vgbel BINARY SEARCH. \*\*\* IF sy-subrc \<\> 0. \*\*\* CLEAR
    lw_final. \*\*\* CONTINUE. \*\*\* ENDIF.

-      ELSE.

-        CLEAR lw_final.

-        CONTINUE.

-      ENDIF.
        ELSE.
          CLEAR lw_final.
          CONTINUE.
        ENDIF.
        " EOA

        IF p_rcust EQ abap_true.
          READ TABLE gt_data_tmp INTO gw_data WITH KEY tknum = lw_shortage-tknum
                                                   vbeln = lw_shortage-vbeln  BINARY SEARCH.

-      READ TABLE lt_vbrk INTO lw_vbrk WITH KEY vbeln = lw_shortage-bill_doc_no BINARY SEARCH.
          IF sy-subrc EQ 0 AND gw_data-inco1 NE 'FRB' AND gw_data-flag = abap_false.
            lw_final-incoterm = gw_data-inco1.
            lw_final-spart = gw_data-spart.
            lw_final-vtweg = gw_data-vtweg.
            lw_final-kunrg =  gw_data-kunrg.
            lw_final-name1 =  gw_data-name1.
            lw_final-bukrs =  gw_data-bukrs.

-        READ TABLE lt_kna1 INTO lw_kna1 WITH KEY kunnr = lw_vbrk-kunrg BINARY SEARCH.

-        IF sy-subrc = 0.

-          lw_final-kunrg =  gw_data-kunnr.

-          lw_final-name1 =  gw_data-name1.

-        ENDIF.

          ELSE.
            CLEAR: lw_final, lw_shortage.
            CONTINUE.
          ENDIF.
        ELSEIF p_fcust EQ abap_true.
          READ TABLE gt_data_tmp INTO gw_data WITH KEY tknum = lw_shortage-tknum
                                                   vbeln = lw_shortage-vbeln BINARY SEARCH.

-      READ TABLE lt_vbrk INTO lw_vbrk WITH KEY vbeln = lw_shortage-bill_doc_no BINARY SEARCH.
          IF sy-subrc EQ 0 AND  gw_data-inco1 EQ 'FRB'.
            lw_final-incoterm =  gw_data-inco1.
            lw_final-spart =  gw_data-spart.
            lw_final-vtweg = gw_data-vtweg.
            lw_final-kunrg =  gw_data-kunrg.
            lw_final-name1 =  gw_data-name1.
            lw_final-bukrs =  gw_data-bukrs.

-        READ TABLE lt_kna1 INTO lw_kna1 WITH KEY kunnr = lw_vbrk-kunrg BINARY SEARCH.

-        IF sy-subrc = 0.

-          lw_final-kunrg = lw_kna1-kunnr.

-          lw_final-name1 = lw_kna1-name1.

-        ENDIF.
          ELSE.
            CLEAR: lw_final, lw_shortage.
            CONTINUE.
          ENDIF.
        ENDIF.


        MOVE-CORRESPONDING lw_shortage TO lw_final.

-      BOC Santhosh Ratnala (Change has been doen for the FCPL to Customer scenario Customer credit amount to be passed to LD credit note)

-      (change required because for the Invoice amount is Transporter recover amount with 1.25 percentage, which calculated at platform.)\

-      Customer required 1 percentage for recovery
        IF p_fcust = abap_true.
          lw_final-invoice_amt = lw_final-cust_credit_amt. "lw_final-recovery_val.
        ENDIF.

        IF  lw_final-invoice_amt IS INITIAL.
          lw_final-invoice_amt = lw_final-recovery_val.

-      EOC by santhosh ratnala
        ENDIF.

        lw_final-app_cust_amt = lw_final-cust_credit_amt.

-    lw_final-spart = s_spart-low.

-    lw_final-vtweg = s_vtweg-low.
        READ TABLE lt_bkpf INTO lw_bkpf WITH KEY xblnr = lw_shortage-invoice1 BINARY SEARCH.
        IF sy-subrc EQ 0.
          lw_final-account_doc1 = lw_bkpf-belnr.
        ENDIF.

        READ TABLE gt_bkpf INTO gw_bkpf WITH KEY xblnr = lw_shortage-invoice2 BINARY SEARCH.
        IF sy-subrc EQ 0.
          lw_final-account_doc2 = gw_bkpf-belnr.
        ENDIF.

        READ TABLE lt_bkpf INTO gw_bkpf WITH KEY xblnr = lw_shortage-fcpl_by_ril BINARY SEARCH.
        IF sy-subrc EQ 0.
          lw_final-account_doc3 = gw_bkpf-belnr.
        ENDIF.

        APPEND lw_final TO gt_final.
        CLEAR :lw_final, lw_bkpf,lw_shortage,gw_bkpf.

    ENDLOOP. "As discussed with FTM(Dipankar) changes commented on
    31-10-2019"may be require in later "added by NUM_005 (Trupti) on
    10-09-2019 \*\*\* TYPES: BEGIN OF lty_ldcust, \*\*\* vtweg TYPE
    vtweg, \*\*\* spart TYPE spart, \*\*\* kschl TYPE kschl, \*\*\* END
    OF lty_ldcust. \*\*\* DATA: lt_ldcust TYPE TABLE OF lty_ldcust,
    \*\*\* lw_ldcust TYPE lty_ldcust. \*\*\* IF p_petc IS NOT INITIAL
    \*\*\* AND p_rsr_o IS NOT INITIAL. *** *** IF p_rcust IS NOT INITIAL
    OR p_fcust IS NOT INITIAL. \*\*\*\* IF s_vtweg IS NOT INITIAL OR
    s_spart IS NOT INITIAL. \*\*\* LOOP AT lt_ld_cust INTO lw_ld_cust.
    \*\*\* lw_ldcust-vtweg = lw_ld_cust-distchnl. \*\*\* lw_ldcust-spart
    = lw_ld_cust-div. \*\*\* IF lw_ld_cust-cnd1 IS NOT INITIAL. \*\*\*
    lw_ldcust-kschl = lw_ld_cust-cnd1. \*\*\* APPEND lw_ldcust TO
    lt_ldcust. \*\*\* CLEAR lw_ldcust-kschl. \*\*\* ENDIF. *** *** IF
    lw_ld_cust-cnd2 IS NOT INITIAL. \*\*\* lw_ldcust-kschl =
    lw_ld_cust-cnd2. \*\*\* APPEND lw_ldcust TO lt_ldcust. \*\*\* CLEAR
    lw_ldcust-kschl. \*\*\* ENDIF. *** *** IF lw_ld_cust-cnd3 IS NOT
    INITIAL. \*\*\* lw_ldcust-kschl = lw_ld_cust-cnd3. \*\*\* APPEND
    lw_ldcust TO lt_ldcust. \*\*\* CLEAR lw_ldcust-kschl. \*\*\* ENDIF.
    *** *** IF lw_ld_cust-cnd4 IS NOT INITIAL. \*\*\* lw_ldcust-kschl =
    lw_ld_cust-cnd4. \*\*\* APPEND lw_ldcust TO lt_ldcust. \*\*\* CLEAR
    lw_ldcust-kschl. \*\*\* ENDIF. *** *** IF lw_ld_cust-cnd5 IS NOT
    INITIAL. \*\*\* lw_ldcust-kschl = lw_ld_cust-cnd5. \*\*\* APPEND
    lw_ldcust TO lt_ldcust. \*\*\* CLEAR lw_ldcust-kschl. \*\*\* ENDIF.
    *** *** IF lw_ld_cust-cnd6 IS NOT INITIAL. \*\*\* lw_ldcust-kschl =
    lw_ld_cust-cnd6. \*\*\* APPEND lw_ldcust TO lt_ldcust. \*\*\* CLEAR
    lw_ldcust-kschl. \*\*\* ENDIF. *** *** IF lw_ld_cust-cnd7 IS NOT
    INITIAL. \*\*\* lw_ldcust-kschl = lw_ld_cust-cnd7. \*\*\* APPEND
    lw_ldcust TO lt_ldcust. \*\*\* CLEAR lw_ldcust-kschl. \*\*\* ENDIF.
    *** *** IF lw_ld_cust-cnd8 IS NOT INITIAL. \*\*\* lw_ldcust-kschl =
    lw_ld_cust-cnd8. \*\*\* APPEND lw_ldcust TO lt_ldcust. \*\*\* CLEAR
    lw_ldcust-kschl. \*\*\* ENDIF. *** *** IF lw_ld_cust-cnd9 IS NOT
    INITIAL. \*\*\* lw_ldcust-kschl = lw_ld_cust-cnd9. \*\*\* APPEND
    lw_ldcust TO lt_ldcust. \*\*\* CLEAR lw_ldcust-kschl. \*\*\* ENDIF.
    *** *** IF lw_ld_cust-cnd10 IS NOT INITIAL. \*\*\* lw_ldcust-kschl =
    lw_ld_cust-cnd10. \*\*\* APPEND lw_ldcust TO lt_ldcust. \*\*\* CLEAR
    lw_ldcust-kschl. \*\*\* ENDIF. *** *** ENDLOOP. *** *** SORT
    lt_ldcust BY vtweg spart kschl. \*\*\* DELETE ADJACENT DUPLICATES
    FROM lt_ldcust COMPARING vtweg spart kschl. \*\*\* FIELD-SYMBOLS
    `<lfs_final_cust>`{=html} TYPE lty_final. *** *** LOOP AT gt_final
    ASSIGNING `<lfs_final_cust>`{=html}. \*\*\* READ TABLE lt_ldcust
    INTO lw_ldcust \*\*\* WITH KEY vtweg =
    `<lfs_final_cust>`{=html}-vtweg \*\*\* spart =
    `<lfs_final_cust>`{=html}-spart \*\*\* kschl =
    `<lfs_final_cust>`{=html}-chrg_code BINARY SEARCH. \*\*\* IF
    sy-subrc NE 0. \*\*\* `<lfs_final_cust>`{=html}-chrg_code = 'X'.
    \*\*\* ENDIF. \*\*\* ENDLOOP. \*\*\* DELETE gt_final WHERE chrg_code
    EQ 'X'. \*\*\*\* ENDIF. \*\*\* ENDIF. \*\*\* ENDIF." end on
    10-09-2019 "end of comment on 31-10-2019

    REFRESH: gt_zsce_shortage_gt, lt_bkpf.

    IF gt_final\[\] IS NOT INITIAL.

        CLEAR:gt_final_temp.
        gt_final_temp = gt_final.
        SORT gt_final_temp BY chrg_code.
        DELETE gt_final_temp WHERE chrg_code IS INITIAL.
        DELETE ADJACENT DUPLICATES FROM gt_final_temp COMPARING chrg_code.

        IF  gt_final_temp  IS NOT INITIAL.

          SELECT spras
                 kvewe
                 kappl
                 kschl
                 vtext
                 FROM t685t
                 INTO TABLE gt_t685t
                 FOR ALL ENTRIES IN gt_final_temp
                 WHERE  spras = sy-langu
                 AND  kvewe = 'A'
                 AND  kappl = 'F'
                 AND  kschl = gt_final_temp-chrg_code.
          IF sy-subrc = 0.
            SORT  gt_t685t BY  kschl.
          ENDIF.

          SELECT  name
                  numb
                  kschl
                  remarks
                  FROM zlog_stlmntvr
                  INTO TABLE gt_cond_desc
                  WHERE name = 'ZSCE_LD_CONDITIONS_DESC'
                  AND   active = abap_true.
          IF sy-subrc = 0.
            SORT gt_cond_desc BY kschl.
          ENDIF.
        ENDIF.

    ENDIF.

    LOOP AT gt_final ASSIGNING `<lfs_final>`{=html}. READ TABLE gt_t685t
    INTO gw_t685t WITH KEY kschl = `<lfs_final>`{=html}-chrg_code BINARY
    SEARCH. IF sy-subrc = 0. `<lfs_final>`{=html}-vtext =
    gw_t685t-vtext. ELSE. READ TABLE gt_cond_desc INTO gw_cond_desc WITH
    KEY kschl = `<lfs_final>`{=html}-chrg_code BINARY SEARCH. IF
    sy-subrc = 0. `<lfs_final>`{=html}-vtext = gw_cond_desc-remarks.
    ENDIF. ENDIF.

-    ELSEIF <lfs_final>-chrg_code = 'YGAS'.

-      <lfs_final>-vtext = 'Gas Shrtg Recovery'(078).

    \*\*\* added by Rahul Lal CD CD 8053208

-    ELSEIF <lfs_final>-chrg_code = 'YRAR'.

-      <lfs_final>-vtext = 'RARFS Recovery'(082).

-    ELSEIF <lfs_final>-chrg_code = 'YUNB'.

-      <lfs_final>-vtext = 'Unbill Shrtg Recovery'(083).

    \*\*\* added by Rahul Lal CD CD 8053208

-    ENDIF.
        CLEAR:lw_final.

    ENDLOOP.

    IF gt_final\[\] IS INITIAL. MESSAGE 'No data found'(022) TYPE 'S'
    DISPLAY LIKE 'E'. "#EC NOTEXT CLEAR:gv_flg. gv_flg = 'X'. EXIT.
    ENDIF.

    ENDMETHOD. "road_ril_to_cust_fetch_qwik_data

    METHOD display_log.

    DATA: lo_table TYPE REF TO cl_salv_table, lo_functions TYPE REF TO
    cl_salv_functions_list, lo_columns TYPE REF TO cl_salv_columns,
    lo_disp_sett TYPE REF TO cl_salv_display_settings, lo_selections
    TYPE REF TO cl_salv_selections, lw_title TYPE lvc_title, lt_logg
    TYPE ltt_log.

    IF lt_log IS NOT INITIAL. lt_logg = lt_log. \*----\> Create an alv
    table TRY. cl_salv_table=\>factory( IMPORTING r_salv_table =
    lo_table CHANGING t_table = lt_logg ). CATCH cx_salv_msg . "#EC
    NO_HANDLER

        ENDTRY.

\*-----\> set screen status lo_table-\>set_screen_status( EXPORTING
report = 'SAPMZLSD' pfstatus = 'DIALOG_STATUS' set_functions =
lo_table-\>c_functions_all ).

\*-----\> Functions lo_functions = lo_table-\>get_functions( ).
lo_functions-\>set_all( 'X' ).

\*... set the columns technical lo_columns = lo_table-\>get_columns( ).
lo_columns-\>set_optimize( 'X' ).

\*... set the size and position of the Popup via coordinates
lo_table-\>set_screen_popup( start_column = 1 end_column = 100
start_line = 1 end_line = 15 ).

\*... Set Title for Display lw_title = text-019. lo_disp_sett =
lo_table-\>get_display_settings( ). lo_disp_sett-\>set_list_header(
lw_title ).

      lo_selections = lo_table->get_selections( ).
      lo_selections->set_selection_mode( if_salv_c_selection_mode=>row_column ).

\*... Display the table lo_table-\>display( ). ENDIF.

ENDMETHOD. "display_log

METHOD create_invoice_ril_cust.

    TYPES: BEGIN OF lty_vbpa,
           vbeln TYPE vbeln,
           posnr TYPE posnr,
           parvw TYPE parvw,
           kunnr TYPE kunnr,
           END OF lty_vbpa,

           BEGIN OF lty_log,
           unq_ref_no TYPE zunq_ref_no,
           invoic TYPE zinvoice1,
           status TYPE string,
           END OF lty_log,

           BEGIN OF lty_bkpf,
           bukrs TYPE bukrs,
           belnr TYPE belnr_d,
           gjahr TYPE gjahr,
           xblnr TYPE xblnr1,
           END OF lty_bkpf,

           BEGIN OF lty_tot_credit_amt,
           bill_doc_no TYPE vbeln_vl,
           tot_amt TYPE zcust_cred_amt,
           END OF lty_tot_credit_amt,

           BEGIN OF lty_vbrp,
           vbeln      TYPE vbeln_vf,
           posnr      TYPE posnr_vf,
           vrkme TYPE  vrkme,
           fklmg TYPE fklmg,
           pstyv TYPE  pstyv,
           spart      TYPE spart,
           werks      TYPE werks_d,
           prctr      TYPE prctr,
           vkorg_auft TYPE vkorg_auft,
           vtweg_auft TYPE vtweg_auft,
           END OF lty_vbrp,

           BEGIN OF lty_vbrk,
            vbeln TYPE vbrk-vbeln,
            kdgrp TYPE vbrk-kdgrp,
           END OF lty_vbrk,

           BEGIN OF lty_marc,
           matnr TYPE matnr,
           werks TYPE werks_d,
           prctr TYPE prctr,
           END OF lty_marc,
           BEGIN OF lty_matdiv,
           matnr TYPE matnr,
           END OF lty_matdiv,

           BEGIN OF lty_zlog_stlmntvr,
            name TYPE zlog_stlmntvr-name,
            active TYPE zlog_stlmntvr-active,
            remarks TYPE zlog_stlmntvr-remarks,
            matnr TYPE zlog_stlmntvr-matnr,
          END OF lty_zlog_stlmntvr.

    DATA: lt_vbpa            TYPE TABLE OF lty_vbpa,
          lt_log             TYPE TABLE OF lty_log,
          lt_vbrp            TYPE TABLE OF lty_vbrp,
          lt_vbrp_t2            TYPE TABLE OF lty_vbrp,
          lt_vbrp_t          TYPE TABLE OF lty_vbrp,
          lt_marc            TYPE TABLE OF lty_marc,
          lw_marc            TYPE          lty_marc,
          lt_billingdatain   TYPE STANDARD TABLE OF bapivbrk,
          lt_return          TYPE TABLE OF bapiret1,
          lt_bkpf            TYPE TABLE OF lty_bkpf,
          lw_bkpf            TYPE          lty_bkpf,
          lt_conditiondatain TYPE STANDARD TABLE OF bapikomv,
          lt_success         TYPE TABLE OF bapivbrksuccess,
          lw_vbpa            TYPE          lty_vbpa,
          lw_log             TYPE          lty_log,
          lw_vbrp            TYPE          lty_vbrp,
          lw_vbrp_t2            TYPE          lty_vbrp,
          lt_final           TYPE TABLE OF lty_final,
          lt_final_in           TYPE TABLE OF lty_final,
          lt_final_temp      TYPE TABLE OF lty_final,
          lt_xblnr           TYPE TABLE OF xblnr1,
          lw_final           TYPE          lty_final,
          lw_final_temp      TYPE          lty_final,
          lt_selected_row    TYPE TABLE OF lvc_s_row,
          lw_selected_row    TYPE          lvc_s_row,
          lw_billingdatain   TYPE          bapivbrk,
          lw_conditiondatain TYPE          bapikomv,
          lw_return          TYPE          bapiret1,
          lw_success         TYPE          bapivbrksuccess,
          lw_testrun         TYPE          bapivbrktestrun-testrun,
          lw_creatordatain   TYPE          bapicreatordata,
          lw_flag            TYPE          char1,
          lw_tabix           TYPE          sy-tabix,
          lw_netvalue        TYPE          zcust_cred_amt,

\*\* lw_sales_unit TYPE vrkme, lt_matdiv TYPE TABLE OF lty_matdiv,
lw_matdiv TYPE lty_matdiv, lt_mat_r TYPE RANGE OF matnr, lw_mat_r LIKE
LINE OF lt_mat_r, lw_zlog_stlmntvr TYPE lty_zlog_stlmntvr, lt_vbrk TYPE
TABLE OF lty_vbrk, lw_vbrk TYPE lty_vbrk.

    "added by col_048 on 01-02-2019
    TYPES: BEGIN OF lty_exec_var,
           name  TYPE rvari_vnam,
           numb  TYPE tvarv_numb,
           matnr TYPE matnr,
           spart TYPE spart,
           END OF lty_exec_var.
    DATA: lt_vbrp1 TYPE TABLE OF lty_vbrp,
          lt_exec_var TYPE TABLE OF lty_exec_var,
          lw_exec_var TYPE lty_exec_var.

    "end on 01-02-2019

    FIELD-SYMBOLS: <lfs_final>    TYPE lty_final.
    CONSTANTS : lc_varname TYPE rvari_vnam VALUE 'ZSCE_SHRT_FCPL_SERV_MATNR',
                lc_i       TYPE c VALUE 'I',
                lc_eq      TYPE char2 VALUE 'EQ',
                lc_matril  TYPE matnr VALUE 'LIQDAMAGE',
                lc_name    TYPE rvari_vnam VALUE 'ZSCE_LDSHORT_MATNR',
                c_cond_type TYPE kscha VALUE 'YSHR'.

    DATA: lw_dest       TYPE char70,
          lw_fcust       TYPE char1.
    CONSTANTS:lc_qwik_name TYPE rvari_vnam VALUE 'ZSCM_QWIK_CROSSSERVEER_LD_RFC',
              lc_61         TYPE spart VALUE '61'.


    CLEAR lw_zlog_stlmntvr.
    SELECT name
           active
           remarks
           matnr FROM zlog_stlmntvr UP TO 1 ROWS
                 INTO lw_zlog_stlmntvr
                 WHERE name = lc_name
                   AND active = abap_true.
    ENDSELECT.

    " Check changed data
    CALL METHOD go_ref_alv->check_changed_data( ).

    "@ Get selected reocords
    CALL METHOD go_ref_alv->get_selected_rows
      IMPORTING
        et_index_rows = lt_selected_row.

    IF lt_selected_row IS INITIAL.
      MESSAGE 'Please select at least one record to process'(043) TYPE 'S' DISPLAY LIKE 'E'. "#EC NOTEXT
      RETURN.
    ENDIF.

    LOOP AT lt_selected_row INTO lw_selected_row.
      IF lw_selected_row-rowtype IS INITIAL.
        READ TABLE gt_final INTO lw_final INDEX lw_selected_row-index.
        IF sy-subrc EQ 0.

          IF p_rcust EQ abap_true.

            IF lw_final-app_cust_amt IS NOT INITIAL.

              IF lw_final-app_cust_amt <= lw_final-cust_credit_amt.
                APPEND lw_final TO lt_final.
                CLEAR lw_final.
              ELSE.

-            MESSAGE i040(zlog) WITH text-744 lw_final-vbeln .
                  CLEAR lv_msg.
                  CONCATENATE 'Approved Credit Amount Cannot be greater than Customer Credit amount for Billing Document:'(045) "#EC NOTEXT
                               lw_final-bill_doc_no
                               INTO lv_msg
                               SEPARATED BY space.
                  MESSAGE lv_msg TYPE 'I'.
                ENDIF.
              ELSE.
                CLEAR lv_msg.
                CONCATENATE 'Approved Customer Credit Amount for'(046) "#EC NOTEXT
                            lw_final-bill_doc_no
                            'Should not be zero'(047)         "#EC NOTEXT
                            INTO lv_msg SEPARATED BY space.
                MESSAGE lv_msg TYPE 'I'.
              ENDIF.

    \*\*\*\*\*\*\*\* eoc BY RIGV_010 ELSE. APPEND lw_final TO lt_final.
    CLEAR lw_final. ENDIF.

          ENDIF.
        ENDIF.

    ENDLOOP.

    IF lt_final IS NOT INITIAL.

        SELECT SINGLE remarks
         FROM zlog_stlmntvr CLIENT SPECIFIED
         INTO lw_dest
         WHERE mandt = sy-mandt
           AND name = lc_qwik_name
           AND kschl = 'H'
           AND active = abap_true.
        IF sy-subrc <> 0.
          CLEAR lw_dest.
        ENDIF.

        IF gw_qwik_flg = abap_true AND p_rcust EQ abap_true.
          SORT lt_final BY bill_doc_no.
          DELETE lt_final WHERE bill_doc_no IS INITIAL.
          DELETE ADJACENT DUPLICATES FROM lt_final COMPARING bill_doc_no.
          CLEAR:lt_final_in.
          lt_final_in =  lt_final.
          CLEAR:lw_fcust,lt_final.
          CLEAR:lt_return.
          IF lw_dest IS NOT INITIAL.
            CALL FUNCTION 'Z_SCME_BILLINGDOC_GET_DATA' DESTINATION lw_dest
              EXPORTING
                i_fcust      = lw_fcust
                it_final     = lt_final_in
              IMPORTING
                et_vbpa      = lt_vbpa
                et_vbrp      = lt_vbrp
                et_matdiv    = lt_matdiv
                et_vbrk      = lt_vbrk
                et_exec_var  = lt_exec_var
                et_marc      = lt_marc
                et_bkpf      = lt_bkpf
                et_log       = lt_log
                et_final_out = lt_final
              TABLES
                lt_return    = lt_return.
            READ TABLE lt_return INTO lw_return WITH KEY type = 'E'.
            IF sy-subrc EQ 0.
              MESSAGE lw_return-message
                         TYPE 'S' DISPLAY LIKE 'E'.
              RETURN.
            ELSE.
              SORT : lt_vbpa  BY vbeln parvw,
                     lt_vbrp  BY vbeln,
                     lt_vbrk  BY vbeln,
                     lt_exec_var BY spart,
                     lt_marc     BY werks,
                     lt_bkpf BY xblnr.
            ENDIF.
          ENDIF.
        ELSE.

          IF gw_qwik_flg = abap_true AND p_fcust EQ abap_true.

            SORT lt_final BY bill_doc_no.
            DELETE lt_final WHERE bill_doc_no IS INITIAL.
            DELETE ADJACENT DUPLICATES FROM lt_final COMPARING bill_doc_no.
            CLEAR:lw_fcust.
            lw_fcust = abap_true.
            CLEAR:lt_return.
            IF lw_dest IS NOT INITIAL.
              CALL FUNCTION 'Z_SCME_BILLINGDOC_GET_DATA' DESTINATION lw_dest
                EXPORTING
                  i_fcust     = lw_fcust
                  it_final    = lt_final
                IMPORTING
                  et_vbpa     = lt_vbpa
                  et_vbrp     = lt_vbrp
                  et_matdiv   = lt_matdiv
                  et_vbrk     = lt_vbrk
                  et_exec_var = lt_exec_var
                  et_marc     = lt_marc
                  et_bkpf     = lt_bkpf
                  et_log      = lt_log
                TABLES
                  lt_return   = lt_return.
              READ TABLE lt_return INTO lw_return WITH KEY type = 'E'.
              IF sy-subrc EQ 0.
                MESSAGE lw_return-message
                           TYPE 'S' DISPLAY LIKE 'E'.
                RETURN.
              ELSE.
                SORT : lt_vbpa  BY vbeln parvw,
                       lt_vbrp  BY vbeln,
                       lt_vbrk  BY vbeln,
                       lt_exec_var BY spart,
                       lt_marc     BY werks,
                       lt_bkpf BY xblnr.
              ENDIF.
            ENDIF.

          ELSE.
            SORT lt_final BY bill_doc_no.
            DELETE lt_final WHERE bill_doc_no IS INITIAL.
            DELETE ADJACENT DUPLICATES FROM lt_final COMPARING bill_doc_no.
            "@ Fetch customer details
            IF lt_final IS NOT INITIAL.
              SELECT vbeln posnr parvw kunnr
                FROM vbpa CLIENT SPECIFIED
                INTO TABLE lt_vbpa
                FOR ALL ENTRIES IN lt_final
                WHERE mandt = sy-mandt
                AND   vbeln = lt_final-bill_doc_no.
              IF sy-subrc EQ 0.
                SORT lt_vbpa BY vbeln parvw.
              ELSE.
                MESSAGE 'Customer details not found'(048)     "#EC NOTEXT
                          TYPE 'S' DISPLAY LIKE 'E'.
                RETURN.
              ENDIF.

              "Fetch plant and profit center
              SELECT vbeln
                     posnr
                vrkme
                fklmg
                pstyv

-        eoc
                spart werks prctr vkorg_auft vtweg_auft
                FROM vbrp CLIENT SPECIFIED
                INTO TABLE lt_vbrp
                FOR ALL ENTRIES IN lt_final
                WHERE mandt = sy-mandt
                AND   vbeln = lt_final-bill_doc_no.
              IF sy-subrc EQ 0.
                SORT lt_vbrp BY vbeln.
                IF p_fcust EQ abap_true.
                  lt_vbrp_t[] = lt_vbrp[].
                  SORT lt_vbrp_t BY spart.
                  DELETE ADJACENT DUPLICATES FROM lt_vbrp_t COMPARING spart.
                  IF lt_vbrp_t IS NOT INITIAL.
                    SELECT matnr FROM zlog_exec_var
                                  INTO TABLE lt_matdiv
                                  FOR ALL ENTRIES IN lt_vbrp_t
                                  WHERE name = lc_varname
                                  AND  spart EQ lt_vbrp_t-spart
                                  AND  active = abap_true.
                    IF sy-subrc EQ 0.
                      LOOP AT lt_matdiv INTO lw_matdiv.
                        lw_mat_r-sign   = lc_i.
                        lw_mat_r-option = lc_eq.
                        lw_mat_r-low    = lw_matdiv-matnr.
                        APPEND lw_mat_r TO lt_mat_r.
                        CLEAR  : lw_mat_r.
                      ENDLOOP.
                    ENDIF.
                  ENDIF.

                  lt_vbrp_t[] = lt_vbrp[].  " lt_vbrp Table is already sorted by vbeln
                  DELETE ADJACENT DUPLICATES FROM lt_vbrp_t COMPARING vbeln.
                  DELETE lt_vbrp_t WHERE vbeln IS INITIAL.
                  IF lt_vbrp_t IS NOT INITIAL.
                    SELECT vbeln
                           kdgrp INTO TABLE lt_vbrk
                                 FROM vbrk
                                 FOR ALL ENTRIES IN lt_vbrp_t
                                 WHERE vbeln = lt_vbrp_t-vbeln.
                    IF sy-subrc = 0.
                      SORT lt_vbrk BY vbeln.
                    ENDIF.
                  ENDIF.
                  CLEAR lt_vbrp_t.


                ELSE.
                  lw_mat_r-sign   = lc_i.
                  lw_mat_r-option = lc_eq.
                  lw_mat_r-low    = lc_matril.
                  APPEND lw_mat_r TO lt_mat_r.
                  CLEAR  : lw_mat_r.
                ENDIF.

              ELSE.
                MESSAGE 'Plant or profit center not found for query document'(049) "#EC NOTEXT
                TYPE 'S' DISPLAY LIKE 'E'.
                RETURN.
              ENDIF.

              lt_vbrp1 = lt_vbrp.
              SORT lt_vbrp1 BY spart.
              DELETE lt_vbrp1 WHERE spart IS INITIAL.
              DELETE ADJACENT DUPLICATES FROM lt_vbrp1 COMPARING spart.
              IF lt_vbrp1 IS NOT INITIAL.
                SELECT name numb matnr spart
                   FROM zlog_exec_var
                     INTO TABLE lt_exec_var
                      FOR ALL ENTRIES IN lt_vbrp1
                      WHERE name = lc_varname "'ZSCE_SHRT_FCPL_SERV_MATNR'
                       AND spart = lt_vbrp1-spart.
                IF sy-subrc EQ 0.
                  SORT lt_exec_var BY spart.
                ENDIF.
              ENDIF.

            ENDIF.

            "@ fetch plant and profit center for liq-damage
            REFRESH lt_final_temp.
            lt_final_temp = lt_final.
            SORT lt_final_temp BY zzserv_plant.
            DELETE lt_final_temp WHERE zzserv_plant IS INITIAL.
            DELETE ADJACENT DUPLICATES FROM lt_final_temp COMPARING zzserv_plant.
            IF lt_final_temp IS NOT INITIAL.
              SELECT  matnr
                      werks
                      prctr
              FROM marc CLIENT SPECIFIED
              INTO TABLE lt_marc
              FOR ALL ENTRIES IN lt_final_temp
              WHERE mandt = sy-mandt
                AND matnr IN lt_mat_r

-    AND   MATNR = 'LIQDAMAGE'
              AND   werks = lt_final_temp-zzserv_plant.
              IF sy-subrc EQ 0.
                SORT lt_marc BY werks.
              ENDIF.
            ENDIF.
            REFRESH lt_final_temp.
          ENDIF.


          "Before creating customer inovice check whether FCPL-Transpoter invoice
          "is created or not
          SORT lt_final BY invoice1 account_doc1.
          READ TABLE lt_final INTO lw_final WITH KEY invoice1 = space
                                                     account_doc1 = space.
          IF sy-subrc EQ 0.
            lw_log-unq_ref_no = lw_final-bill_doc_no.
            lw_log-status     = 'FCPL-To-Transpoter invoice or accounting no. not found'(050). "#EC NOTEXT
            APPEND lw_log TO lt_log.
            CLEAR lw_log.
            DELETE lt_final WHERE invoice1 IS INITIAL OR account_doc1 IS INITIAL.
          ENDIF.

          IF p_fcust EQ abap_false.
            "Check whether RIL-To-FCPL inovice is generated or not
            SORT lt_final BY invoice2  account_doc2.
            READ TABLE lt_final INTO lw_final WITH KEY invoice2 = space
                                                       account_doc2 = space.
            IF sy-subrc EQ 0.
              lw_log-unq_ref_no = lw_final-bill_doc_no.
              lw_log-status     = 'RIL-To-FCPL invoice or accounting no. not found'(051). "#EC NOTEXT
              APPEND lw_log TO lt_log.
              CLEAR lw_log.
              DELETE lt_final WHERE invoice2 IS INITIAL OR account_doc2 IS INITIAL.
            ENDIF.

            "@ Check whether Credit note invoice is genereated or not
            SORT lt_final BY fcpl_by_ril account_doc3.
            READ TABLE lt_final INTO lw_final WITH KEY fcpl_by_ril = space
                                                       account_doc3 = space.
            IF sy-subrc EQ 0.
              lw_log-unq_ref_no = lw_final-bill_doc_no.
              lw_log-status     = 'Credit note invoice or accounting no. not found'(052). "#EC NOTEXT
              APPEND lw_log TO lt_log.
              CLEAR lw_log.
              DELETE lt_final WHERE fcpl_by_ril IS INITIAL OR account_doc3 IS INITIAL.
            ENDIF.

          ENDIF.


          "@ Check whether already customer invoice generated or not
          LOOP AT lt_final INTO lw_final WHERE invoice3 IS NOT INITIAL.
            lw_log-unq_ref_no = lw_final-bill_doc_no.
            lw_log-status     = 'Already customer invoice exits'(053). "#EC NOTEXT
            lw_log-invoic     = lw_final-invoice3.
            APPEND lw_log TO lt_log.
            CLEAR lw_log.
          ENDLOOP.

          "@ Check whether already customer invoice is generated or not
          DELETE lt_final WHERE invoice3 IS NOT INITIAL.

-   ENDIF. IF p_fcust EQ abap_true."Narsimhulu

-        COMENTED BY SANTHOSH CHOWDARY as per satish Chowdary requirement on CR 5058977

-        LOOP AT lt_final ASSIGNING <lfs_final>.

-          IF <lfs_final>-gst_inv_no IS INITIAL OR <lfs_final>-invoice_dt IS INITIAL

-          OR <lfs_final>-invoice_amt IS INITIAL.

-            lw_log-unq_ref_no = <lfs_final>-bill_doc_no.

-            lw_log-status     = 'Enter GST Invoice Details'(054). "#EC NOTEXT

-            APPEND lw_log TO lt_log.

-            CLEAR lw_log.

-            <lfs_final>-status = 'D'.

-          ELSEIF <lfs_final>-dms_no IS INITIAL .

-            lw_log-unq_ref_no = <lfs_final>-bill_doc_no.

-            lw_log-status     = 'Upload GST Invoice'(055). "#EC NOTEXT

-            APPEND lw_log TO lt_log.

-            CLEAR lw_log.

-            <lfs_final>-status = 'D'.

-          ENDIF.

-          READ TABLE lt_vbrk INTO lw_vbrk WITH KEY vbeln = lw_final_temp-bill_doc_no

-                                                           BINARY SEARCH.

-          IF sy-subrc EQ 0 AND lw_vbrk-kdgrp = 'RO'.

-            lw_log-unq_ref_no = <lfs_final>-bill_doc_no.

-            lw_log-status     = 'LD Credit Note Should Be Processed From R-Delight'(057). "#EC NOTEXT

-            APPEND lw_log TO lt_log.

-            CLEAR lw_log.

-            <lfs_final>-status = 'D'.

-          ENDIF.

-        ENDLOOP.

-        COMENTED BY SANTHOSH CHOWDARY as per satish Chowdary requirement on CR 5058977
          ENDIF.
          DELETE lt_final WHERE status = 'D'.

          "Sum customer credit amt against dcpi no.
          SORT: lt_final BY bill_doc_no,
                lt_vbpa BY vbeln,
                gt_final BY bill_doc_no.

          LOOP AT lt_final ASSIGNING <lfs_final>.
            lw_final_temp = <lfs_final>.
            CLEAR lw_netvalue.
            lw_netvalue = lw_netvalue +  <lfs_final>-invoice_amt."    ."<lfs_final>-app_cust_amt "<lfs_final>-cust_credit_amt. "eswara
            AT END OF bill_doc_no.
              IF lw_netvalue LE 0.
                lw_netvalue = lw_netvalue * -1.
              ENDIF.

              lw_billingdatain-ordbilltyp    = 'Z507'.

    \*\* lw_billingdatain-ordbilltyp = 'ZSCR'.
    lw_billingdatain-bill_date = sy-datum. lw_billingdatain-price_date =
    sy-datum. lw_billingdatain-item_categ = 'L2N'.
    lw_billingdatain-serv_date = sy-datum. lw_billingdatain-req_qty = 1.

              IF p_fcust EQ abap_false.
                READ TABLE lt_vbrp INTO lw_vbrp WITH KEY vbeln = lw_final_temp-bill_doc_no
                                                                 BINARY SEARCH.
                IF sy-subrc EQ 0.
                  lw_billingdatain-profit_ctr    = lw_vbrp-prctr.
                  lw_billingdatain-plant         = lw_vbrp-werks.
                  lw_billingdatain-item_categ    = lw_vbrp-pstyv.
                  lw_billingdatain-sales_unit    = lw_vbrp-vrkme.

-            lw_sales_unit                  = lw_vbrp-vrkme.
                ENDIF.

                lw_billingdatain-ref_doc       = lw_final_temp-bill_doc_no.
                lw_billingdatain-ref_doc_ca    = 'M'.


                lw_billingdatain-incoterms2    = 'T07'.


                lt_vbrp_t2 = lt_vbrp.
                DELETE lt_vbrp_t2 WHERE fklmg IS INITIAL.
                SORT lt_vbrp_t2 BY vbeln.
                READ TABLE lt_vbrp_t2 INTO lw_vbrp_t2 WITH KEY vbeln = lw_final_temp-bill_doc_no
                                                                  BINARY SEARCH .
                IF sy-subrc = 0.
                  lw_billingdatain-ref_item =   lw_vbrp_t2-posnr.
                ENDIF.



              ELSE.
                READ TABLE lt_marc INTO lw_marc WITH KEY werks = lw_final_temp-zzserv_plant BINARY SEARCH.
                IF sy-subrc EQ 0.
                  lw_billingdatain-profit_ctr = lw_marc-prctr.
                  lw_billingdatain-plant      = lw_marc-werks.

    \*\*\* lw_billingdatain-material = lw_marc-matnr. "Commented by
    HK/SC 8067514: LD Recovery 15.02.2023 ENDIF.

\*\*\* START changes by HK/SC 8067514: LD Recovery 15.02.2023 DATA:
lw_value1 TYPE zparamvalue1.

              SELECT SINGLE value1 INTO lw_value1
                FROM zparam_flag_sd
                WHERE param1 = 'ZSCE_LDR_SRT_RPT_CLS'
                AND   param2 = 'FCPLCREDITMAT'
                AND   active_flag = 'X'.
              IF sy-subrc IS INITIAL.
                lw_billingdatain-material   = lw_value1.
              ENDIF.

\*\*\* End changes by HK/SC 8067514: LD Recovery 15.02.2023 READ TABLE
lt_vbrp INTO lw_vbrp WITH KEY vbeln = lw_final_temp-bill_doc_no BINARY
SEARCH. IF sy-subrc EQ 0. lw_billingdatain-salesorg =
'1200'."lw_vbrp-vkorg_auft. lw_billingdatain-distr_chan =
'10'."lw_vbrp-vtweg_auft. lw_billingdatain-division = lw_vbrp-spart.
ENDIF.

              lw_billingdatain-doc_type      = 'YCRE'.
              lw_billingdatain-acctasgnmt    = 'MR'.
              lw_billingdatain-country       = 'IN'.
              lw_billingdatain-req_qty       = 1.
              lw_billingdatain-currency      = 'INR'.
              lw_billingdatain-short_text    = 'LDCHGS'.
              lw_billingdatain-taxcl_1mat    = '1'.
              lw_billingdatain-no_matmast    = 'X'.
              IF gw_qwik_flg = abap_true.
                lw_billingdatain-division      = lc_61.
                lw_billingdatain-sales_unit    = lw_vbrp-vrkme.
              ELSE.
                lw_billingdatain-sales_unit    = 'LS'.
              ENDIF.

              lw_billingdatain-purch_ord     = 'RE'.
              CONCATENATE lw_billingdatain-purch_ord <lfs_final>-bill_doc_no INTO lw_billingdatain-purch_ord.  "KALPESH 03.05.2023
              lw_billingdatain-itm_number    = 10.
              lw_billingdatain-incoterms1    = 'EXW'.
              lw_billingdatain-incoterms2    = 'EXW'.
              lw_billingdatain-payment_terms = 'Z003'.
            ENDIF.

            READ TABLE lt_vbpa TRANSPORTING NO FIELDS WITH KEY vbeln = lw_final_temp-bill_doc_no
                                                                   BINARY SEARCH.
            IF sy-subrc EQ 0.
              lw_tabix = sy-tabix.
              LOOP AT lt_vbpa INTO lw_vbpa FROM lw_tabix. " Loop requiered
                IF lw_vbpa-vbeln EQ lw_final_temp-bill_doc_no.
                  IF lw_vbpa-parvw EQ 'AG'.
                    lw_billingdatain-sold_to = lw_vbpa-kunnr.
                  ENDIF.

                  IF lw_vbpa-parvw EQ 'RE'.
                    lw_billingdatain-bill_to = lw_vbpa-kunnr.
                  ENDIF.

                  IF lw_vbpa-parvw EQ 'RG'.
                    lw_billingdatain-payer = lw_vbpa-kunnr.
                  ENDIF.

                  IF lw_vbpa-parvw EQ 'WE'.
                    lw_billingdatain-ship_to = lw_vbpa-kunnr.
                  ENDIF.
                ELSE.
                  EXIT.
                ENDIF.
              ENDLOOP.
            ENDIF.
            CLEAR lw_tabix.

            IF p_fcust EQ abap_true.

              CLEAR:lw_exec_var.
              READ TABLE lt_vbrp INTO lw_vbrp
                 WITH KEY vbeln = <lfs_final>-bill_doc_no BINARY SEARCH.
              IF sy-subrc = 0.
                READ TABLE lt_exec_var INTO lw_exec_var
                   WITH KEY spart = lw_vbrp-spart BINARY SEARCH.
                IF sy-subrc = 0.
                  lw_billingdatain-material = lw_exec_var-matnr.
                ENDIF.
              ENDIF.

              "lw_billingdatain-material = lw_zlog_stlmntvr-matnr.
              lw_billingdatain-profit_ctr = lw_zlog_stlmntvr-remarks.
            ENDIF.


            APPEND lw_billingdatain TO lt_billingdatain.
            CLEAR lw_billingdatain.

            lw_creatordatain-created_by = sy-uname.
            lw_creatordatain-created_on = sy-datum.

            IF gw_qwik_flg = abap_true.
              lw_conditiondatain-data_index = '10'.
            ELSE.
              lw_conditiondatain-data_index = '1'.
            ENDIF.

            lw_conditiondatain-cond_type = 'YSAP'.  "    " Changed by Schandra / Swathi Date 09/01/2020 CD 8035251.

-        lw_conditiondatain-cond_type = c_cond_type.   "Added By Ketan Bhor CD:8035251
              lw_conditiondatain-cond_value = lw_netvalue .
              lw_conditiondatain-cond_curr = 'INR'.
              lw_conditiondatain-cond_p_unt = '1'.

-        lw_conditiondatain-cond_d_unt = 'LS'.

    \*\* lw_conditiondatain-cond_d\_unt = lw_sales_unit .
    lw_conditiondatain-cond_d\_unt = lw_vbrp-vrkme . APPEND
    lw_conditiondatain TO lt_conditiondatain. CLEAR: lw_conditiondatain.

              CALL FUNCTION 'BAPI_BILLINGDOC_CREATEMULTIPLE'
                EXPORTING
                  creatordatain   = lw_creatordatain
                  testrun         = lw_testrun
                TABLES
                  billingdatain   = lt_billingdatain
                  conditiondatain = lt_conditiondatain
                  return          = lt_return
                  success         = lt_success.

              READ TABLE lt_return INTO lw_return WITH KEY type = 'E'.
              IF sy-subrc EQ 0.
                lw_log-unq_ref_no = lw_final_temp-bill_doc_no.
                lw_log-status     = lw_return-message.
                APPEND lw_log TO lt_log.
                CLEAR lw_log.

                CALL FUNCTION 'BAPI_TRANSACTION_ROLLBACK'.
              ELSE.
                READ TABLE lt_success INTO lw_success INDEX 1.
                IF sy-subrc EQ 0 AND lw_success-bill_doc IS NOT INITIAL.
                  CALL FUNCTION 'BAPI_TRANSACTION_COMMIT'
                    EXPORTING
                      wait = 'X'.

                  <lfs_final>-invoice3 = lw_success-bill_doc.
                  APPEND <lfs_final>-invoice3 TO lt_xblnr.

                  lw_log-unq_ref_no = lw_final_temp-bill_doc_no.
                  lw_log-invoic     = <lfs_final>-invoice3.
                  lw_log-status     = 'Success'(044).         "#EC NOTEXT
                  APPEND lw_log TO lt_log.
                  CLEAR lw_log.
                ENDIF.
              ENDIF.
            ENDAT.
            CLEAR: lw_final_temp,lw_final, lw_tabix.
            REFRESH : lt_billingdatain, lt_conditiondatain,
                      lt_return, lt_success.
          ENDLOOP.


          IF gw_qwik_flg = abap_true AND p_fril EQ abap_true.
            IF lw_dest IS NOT INITIAL.

              "@ Fetch accounting no. based on invoice no.
              SORT lt_xblnr BY table_line.
              DELETE lt_xblnr WHERE table_line IS INITIAL.
              DELETE ADJACENT DUPLICATES FROM lt_xblnr COMPARING table_line.
              IF lt_xblnr IS NOT INITIAL.

                CALL FUNCTION 'Z_SCE_QWIK_LD_DATA' DESTINATION lw_dest
                  EXPORTING
                    it_xblnr = lt_xblnr
                  IMPORTING
                    et_bkpf  = lt_bkpf.

                SORT lt_bkpf BY xblnr.
              ENDIF.
            ENDIF.
          ELSE.

            "@ Fetch accounting no. based on invoice no.
            SORT lt_xblnr BY table_line.
            DELETE lt_xblnr WHERE table_line IS INITIAL.
            DELETE ADJACENT DUPLICATES FROM lt_xblnr COMPARING table_line.
            IF lt_xblnr IS NOT INITIAL.
              DO 2 TIMES."60 TIMES.
                SELECT bukrs belnr gjahr xblnr
                  FROM bkpf CLIENT SPECIFIED
                  INTO TABLE lt_bkpf
                  FOR ALL ENTRIES IN lt_xblnr
                  WHERE mandt = sy-mandt
                  AND   xblnr = lt_xblnr-table_line
                  AND   blart = 'RV'.
                IF sy-subrc EQ 0.
                  SORT lt_bkpf BY xblnr.
                  EXIT.
                ELSE.
                  WAIT UP TO 1 SECONDS.
                ENDIF.
              ENDDO.
            ENDIF.
          ENDIF.
          REFRESH lt_xblnr.

        ENDIF.

        "@ update customer invoice and accountin no
        SORT gt_final BY lifnr tknum vbeln bill_doc_no.
        LOOP AT lt_final INTO lw_final WHERE invoice3 IS NOT INITIAL.
          READ TABLE gt_final ASSIGNING <lfs_final> WITH KEY
                                                    lifnr = lw_final-lifnr
                                                    tknum = lw_final-tknum
                                                    vbeln = lw_final-vbeln
                                                    bill_doc_no = lw_final-bill_doc_no
                                                    BINARY SEARCH.
          IF sy-subrc EQ 0 .
            <lfs_final>-invoice3 = lw_final-invoice3.
            READ TABLE lt_bkpf INTO lw_bkpf WITH KEY xblnr = <lfs_final>-invoice3 BINARY SEARCH.
            IF sy-subrc EQ 0.
              <lfs_final>-account_doc4 = lw_bkpf-belnr.
            ENDIF.
          ENDIF.

          UPDATE zsce_shortage_gt SET invoice3     = lw_final-invoice3

-   BOC by MSAT_050 on 29.03.2018 15:18:34 gst_inv_no =
    lw_final-gst_inv_no invoice_dt = lw_final-invoice_dt invoice_amt =
    lw_final-invoice_amt app_cust_amt = lw_final-app_cust_amt

-   EOC by MSAT_050 on 29.03.2018 15:18:34 WHERE lifnr = lw_final-lifnr
    AND tknum = lw_final-tknum AND vbeln = lw_final-vbeln AND
    bill_doc_no = lw_final-bill_doc_no. IF sy-subrc EQ 0. lw_flag =
    abap_true. ENDIF.

          CLEAR: lw_final, lw_bkpf.
        ENDLOOP.

        IF lw_flag = abap_true.
          COMMIT WORK.
          CLEAR lw_flag.
        ENDIF.


        IF go_ref_alv IS BOUND .
          CALL METHOD go_ref_alv->refresh_table_display( ).
        ENDIF.

        IF lt_log IS NOT INITIAL.
          lcl_road_sr=>display_log( lt_log = lt_log  ).
        ENDIF.

        REFRESH: lt_vbpa,lt_vbrp,lt_log,lt_final, lt_bkpf.

    ENDIF.

    ENDMETHOD. "create_invoice_ril_cust

    METHOD create_fi_doc.

    TYPES: BEGIN OF lty_log, unq_ref_no TYPE zunq_ref_no, invoice TYPE
    zinvoice1, status TYPE string, END OF lty_log,

-         BEGIN OF lty_fi_doc,

-         unq_ref_no TYPE zunq_ref_no,

-         fi_invoice TYPE zinvoice1,

-         END OF lty_fi_doc,

             BEGIN OF lty_fcpl_ril,
             lifnr TYPE lifnr,
             uniq TYPE zunq_ref_no2,
             END OF lty_fcpl_ril.

    DATA: lt_fril TYPE TABLE OF lty_fcpl_ril, lt_log TYPE TABLE OF
    lty_log, lt_selected_row TYPE TABLE OF lvc_s\_row, lt_final_temp
    TYPE TABLE OF lty_final, lt_final TYPE TABLE OF lty_final,
    lt_final_fi TYPE TABLE OF lty_final, lt_return TYPE zfiar_status_tt,
    lw_fril TYPE lty_fcpl_ril, lw_bukrs TYPE bukrs, lw_belnr TYPE
    belnr_d, lw_gjahr TYPE gjahr, lw_return TYPE zfiar_status, lw_final
    TYPE lty_final, lw_log TYPE lty_log, lw_selected_row LIKE LINE OF
    lt_selected_row, lw_flag TYPE char1, lw_invoice TYPE vbeln, lw_dest
    TYPE char70.

    CONSTANTS:lc_qwik_name TYPE rvari_vnam VALUE
    'ZSCM_QWIK_CROSSSERVEER_LD_RFC'.

    FIELD-SYMBOLS: "`<lfs_shortage>`{=html} TYPE zsce_shortage_gt,
    `<lfs_final>`{=html} TYPE lty_final.

    REFRESH: lt_log.

    REFRESH :lt_final_temp,lt_selected_row. lt_final_temp = gt_final.

    IF p_tfcp EQ abap_true. SORT lt_final_temp BY lifnr unique_ref_no.
    DELETE ADJACENT DUPLICATES FROM lt_final_temp COMPARING lifnr
    unique_ref_no. ELSEIF p_fril EQ abap_true. SORT lt_final_temp BY
    lifnr unique_ref_no2. DELETE ADJACENT DUPLICATES FROM lt_final_temp
    COMPARING lifnr unique_ref_no2. ENDIF.

    LOOP AT lt_final_temp INTO lw_final. IF p_tfcp EQ abap_true.
    lw_fril-lifnr = lw_final-lifnr. lw_fril-uniq =
    lw_final-unique_ref_no. APPEND lw_fril TO lt_fril. CLEAR lw_fril.
    ELSEIF p_fril EQ abap_true.

          lw_fril-lifnr = lw_final-lifnr.
          lw_fril-uniq  = lw_final-unique_ref_no2.
          APPEND lw_fril TO lt_fril.
          CLEAR lw_fril.
        ENDIF.

    ENDLOOP.

    SORT lt_fril BY lifnr uniq.

    CALL METHOD go_ref_alv-\>get_selected_rows IMPORTING et_index_rows =
    lt_selected_row.

    IF lt_selected_row IS INITIAL. MESSAGE 'Please select atleast one
    row to process'(058) "#EC NOTEXT TYPE 'S' DISPLAY LIKE 'E'. RETURN.
    ENDIF.

    REFRESH: lt_final_temp,lt_log,lt_final,lt_final_fi.

    lt_final = gt_final. lt_final_fi = gt_final.

    SORT: lt_final BY lifnr unique_ref_no2, gt_final BY lifnr
    unique_ref_no.

    LOOP AT lt_selected_row INTO lw_selected_row. IF
    lw_selected_row-rowtype IS INITIAL. READ TABLE lt_final_fi INTO
    lw_final INDEX lw_selected_row-index. IF sy-subrc EQ 0. APPEND
    lw_final TO lt_final_temp. CLEAR lw_final. ENDIF. ELSE. CLEAR
    lw_fril. READ TABLE lt_fril INTO lw_fril INDEX
    lw_selected_row-index. IF sy-subrc EQ 0. IF p_tfcp EQ abap_true.
    READ TABLE gt_final INTO lw_final WITH KEY lifnr = lw_fril-lifnr
    unique_ref_no = lw_fril-uniq BINARY SEARCH. IF sy-subrc EQ 0. APPEND
    lw_final TO lt_final_temp. CLEAR lw_final. ENDIF. ELSEIF p_fril EQ
    abap_true. READ TABLE lt_final INTO lw_final WITH KEY lifnr =
    lw_fril-lifnr unique_ref_no2 = lw_fril-uniq BINARY SEARCH. IF
    sy-subrc EQ 0. APPEND lw_final TO lt_final_temp. CLEAR lw_final.
    ENDIF. ENDIF. ENDIF. ENDIF. ENDLOOP. REFRESH lt_final.

    "@ Checking whether any accounting document is missing or not IF
    p_tfcp EQ abap_true. SORT lt_final_temp BY unique_ref_no invoice1
    account_doc1. DELETE ADJACENT DUPLICATES FROM lt_final_temp
    COMPARING unique_ref_no invoice1 account_doc1. LOOP AT lt_final_temp
    INTO lw_final WHERE account_doc1 IS INITIAL. lw_log-unq_ref_no =
    lw_final-unique_ref_no. lw_log-status = 'FCPL-To-RIL invoice or
    Accounting no. is missing'(059)."#EC NOTEXT APPEND lw_log TO lt_log.
    CLEAR lw_log. ENDLOOP. DELETE lt_final_temp WHERE account_doc1 IS
    INITIAL. ELSEIF p_fril EQ abap_true. SORT lt_final_temp BY
    unique_ref_no2 invoice2 account_doc2. DELETE ADJACENT DUPLICATES
    FROM lt_final_temp COMPARING unique_ref_no2 invoice2 account_doc2.
    LOOP AT lt_final_temp INTO lw_final WHERE account_doc2 IS INITIAL.
    lw_log-unq_ref_no = lw_final-unique_ref_no2. lw_log-status =
    'FCPL-To-RIL invoice or Accounting no. is missing'(060). "#EC NOTEXT
    APPEND lw_log TO lt_log. CLEAR lw_log. ENDLOOP. DELETE lt_final_temp
    WHERE account_doc2 IS INITIAL. ENDIF.

    SELECT SINGLE remarks FROM zlog_stlmntvr CLIENT SPECIFIED INTO
    lw_dest WHERE mandt = sy-mandt AND name = lc_qwik_name AND kschl =
    'H' AND active = abap_true.. IF sy-subrc \<\> 0. CLEAR:lw_dest.
    ENDIF.

    "@ Create FI document LOOP AT lt_final_temp ASSIGNING
    `<lfs_final>`{=html}. IF p_tfcp EQ abap_true. lw_invoice =
    `<lfs_final>`{=html}-invoice1. ELSEIF p_fril EQ abap_true.
    lw_invoice = `<lfs_final>`{=html}-invoice2. ENDIF. IF lw_invoice IS
    NOT INITIAL.

          IF p_fril = abap_true AND gw_qwik_flg = abap_true.
            IF lw_dest IS NOT INITIAL.
              CALL FUNCTION 'Z_SCME_VEND_LDRECOVERY_POST' DESTINATION lw_dest
                EXPORTING
                  i_vbeln  = lw_invoice
                IMPORTING
                  e_bukrs  = lw_bukrs
                  e_belnr  = lw_belnr
                  e_gjahr  = lw_gjahr
                  e_return = lt_return.
            ENDIF.
          ELSE.
            CALL FUNCTION 'Z_FIAR_VEND_LDRECOVERY_POST'
              EXPORTING
                i_vbeln  = lw_invoice
              IMPORTING
                e_bukrs  = lw_bukrs
                e_belnr  = lw_belnr
                e_gjahr  = lw_gjahr
                e_return = lt_return.
          ENDIF.
          IF lt_return IS INITIAL.
            MESSAGE 'FI Document not generated'(061) TYPE 'S' DISPLAY LIKE 'E'. "#EC NOTEXT
            RETURN.
          ENDIF.

          IF p_tfcp EQ abap_true.

            LOOP AT lt_return INTO lw_return WHERE status = 'F'.
              lw_log-unq_ref_no = <lfs_final>-unique_ref_no.
              lw_log-status     = lw_return-message.
              APPEND lw_log TO lt_log.
              CLEAR lw_log.
            ENDLOOP.

            READ TABLE lt_return INTO lw_return WITH KEY status = 'S'.
            IF sy-subrc EQ 0.
              <lfs_final>-fi_doc1 = lw_belnr.
              lw_log-unq_ref_no = <lfs_final>-unique_ref_no.
              lw_log-invoice    = lw_belnr.
              lw_log-status     = 'Success'(044).             "#EC NOTEXT
              APPEND lw_log TO lt_log.
              CLEAR lw_log.
            ENDIF.

          ELSEIF p_fril EQ abap_true.
            LOOP AT lt_return INTO lw_return WHERE status = 'F'.
              lw_log-unq_ref_no = <lfs_final>-unique_ref_no2.
              lw_log-status     = lw_return-message.
              APPEND lw_log TO lt_log.
              CLEAR lw_log.
            ENDLOOP.

            READ TABLE lt_return INTO lw_return WITH KEY status = 'S'.
            IF sy-subrc EQ 0.
              <lfs_final>-fi_doc2 = lw_belnr.

              lw_log-unq_ref_no = <lfs_final>-unique_ref_no2.
              lw_log-invoice    = lw_belnr.
              lw_log-status     = 'Success'(044).             "#EC NOTEXT
              APPEND lw_log TO lt_log.
              CLEAR lw_log.
            ENDIF.
          ENDIF.
        ENDIF.

    ENDLOOP.

    IF p_tfcp EQ abap_true.

-    SORT LT_FINAL_TEMP BY LIFNR TKNUM VBELN BILL_DOC_NO UNIQUE_REF_NO.
        SORT lt_final_temp BY  unique_ref_no.
        LOOP AT gt_final ASSIGNING <lfs_final> WHERE fi_doc1 IS INITIAL.
          READ TABLE lt_final_temp INTO lw_final WITH KEY
                                    unique_ref_no = <lfs_final>-unique_ref_no
                                    BINARY SEARCH.
          IF sy-subrc EQ 0 AND lw_final-fi_doc1 IS NOT INITIAL.
            <lfs_final>-fi_doc1 = lw_final-fi_doc1.
          ENDIF.
          CLEAR lw_final.
        ENDLOOP.

        REFRESH lt_final_temp.
        lt_final_temp = gt_final.
        SORT lt_final_temp BY fi_doc1.
        DELETE lt_final_temp WHERE fi_doc1 IS INITIAL.
        DELETE ADJACENT DUPLICATES FROM lt_final_temp COMPARING fi_doc1.
        LOOP AT lt_final_temp INTO lw_final.

          UPDATE zsce_shortage_gt SET fi_doc1 = lw_final-fi_doc1
                                    WHERE unique_ref_no = lw_final-unique_ref_no.
          IF sy-subrc EQ 0.
            lw_flag = abap_true.
          ENDIF.

        ENDLOOP.

    ELSEIF p_fril EQ abap_true. LOOP AT gt_final ASSIGNING
    `<lfs_final>`{=html} WHERE fi_doc2 IS INITIAL. READ TABLE
    lt_final_temp INTO lw_final WITH KEY lifnr =
    `<lfs_final>`{=html}-lifnr

-                                       tknum = <lfs_final>-tknum

-                                       vbeln = <lfs_final>-vbeln

-                                       bill_doc_no = <lfs_final>-bill_doc_no
                                           unique_ref_no2 = <lfs_final>-unique_ref_no2
                                           BINARY SEARCH.

          IF sy-subrc EQ 0 AND lw_final-fi_doc2 IS NOT INITIAL.
            <lfs_final>-fi_doc2 = lw_final-fi_doc2.
            <lfs_final>-status  = abap_true.
          ENDIF.
          CLEAR lw_final.
        ENDLOOP.

        REFRESH lt_final_temp.
        lt_final_temp = gt_final.
        SORT lt_final_temp BY fi_doc2.
        DELETE lt_final_temp WHERE fi_doc2 IS INITIAL.
        DELETE ADJACENT DUPLICATES FROM lt_final_temp COMPARING fi_doc2.
        LOOP AT lt_final_temp INTO lw_final.

          UPDATE zsce_shortage_gt SET fi_doc2 = lw_final-fi_doc2
                                    WHERE lifnr = lw_final-lifnr

-                                AND   tknum = lw_final-tknum

-                                AND   vbeln = lw_final-vbeln
                                    AND unique_ref_no2 = lw_final-unique_ref_no2.
          IF sy-subrc EQ 0.
            lw_flag = abap_true.
          ENDIF.

        ENDLOOP.

    ENDIF.

    IF lw_flag EQ abap_true. COMMIT WORK. CLEAR lw_flag. ENDIF.

    IF go_ref_alv IS BOUND. CALL METHOD
    go_ref_alv-\>refresh_table_display( ). ENDIF.

    IF lt_log IS NOT INITIAL. lcl_road_sr=\>display_log( lt_log = lt_log
    ). ENDIF.

    CLEAR lw_flag. REFRESH: lt_log,gt_vendor_plant.

    ENDMETHOD. "CREATE_FI_DOC

    METHOD filter_shipment.

    TYPES: BEGIN OF lty_ztrstlmnt, tknum TYPE tknum, vbeln TYPE
    vbeln_vl, counter TYPE zcounter, vsart TYPE vsarttr, mfrgr TYPE
    mfrgr, END OF lty_ztrstlmnt.

    TYPES: BEGIN OF lty_shortage1. INCLUDE TYPE zsce_shortage_gt. TYPES:
    flag TYPE char1, END OF lty_shortage1.

    DATA: lt_shortage TYPE TABLE OF lty_shortage1, lt_ztrstlmnt TYPE
    TABLE OF lty_ztrstlmnt, lw_ztrstlmnt TYPE lty_ztrstlmnt, lw_mfgrp
    LIKE LINE OF s_mfgrp, lw_flag TYPE flag.

    FIELD-SYMBOLS: `<lfs_shortage>`{=html} TYPE lty_shortage1.

    IF s_mfgrp\[\] IS NOT INITIAL AND gt_zsce_shortage_gt IS NOT
    INITIAL.

        "Fetch material freight group
        lt_shortage = gt_zsce_shortage_gt.
        SORT lt_shortage BY tknum.
        DELETE lt_shortage WHERE tknum IS INITIAL.
        DELETE ADJACENT DUPLICATES FROM lt_shortage COMPARING tknum.
        IF lt_shortage IS NOT INITIAL.
          SELECT tknum vbeln counter vsart mfrgr
            FROM ztrstlmnt CLIENT SPECIFIED
            INTO TABLE lt_ztrstlmnt
            FOR ALL ENTRIES IN lt_shortage
            WHERE mandt = sy-mandt
            AND   tknum = lt_shortage-tknum.

-        AND   MFRGR IN S_MFGRP[].
          IF sy-subrc EQ 0.

            IF p_petc = abap_true.
              IF gw_flgmfg = abap_true.
                DELETE lt_ztrstlmnt WHERE mfrgr IN s_mfgrp[]. " IF select option is blank to del RNM data.
              ELSE.
                DELETE lt_ztrstlmnt WHERE mfrgr NOT IN s_mfgrp[].
              ENDIF.
            ELSE.
              DELETE lt_ztrstlmnt WHERE mfrgr NOT IN s_mfgrp[].
            ENDIF.
            SORT lt_ztrstlmnt BY tknum.
          ENDIF.
        ENDIF.
        REFRESH lt_shortage.

        "Delete those shipment whose material not matched in settlement table
        lt_shortage = gt_zsce_shortage_gt.
        CLEAR lw_flag.
        LOOP AT lt_shortage ASSIGNING <lfs_shortage>.
          READ TABLE lt_ztrstlmnt INTO lw_ztrstlmnt WITH KEY tknum = <lfs_shortage>-tknum.
          IF sy-subrc NE 0.
            <lfs_shortage>-flag = abap_true.
            lw_flag = abap_true.
          ENDIF.
        ENDLOOP.

        IF lw_flag EQ abap_true.
          SORT lt_shortage BY flag.
          DELETE lt_shortage WHERE flag = abap_true.
          gt_zsce_shortage_gt = lt_shortage.
          REFRESH lt_shortage.
        ENDIF.

    ENDIF.

    ENDMETHOD. "filter_shipment METHOD filter_qwik_shipment.

    IF p_petc = abap_true OR p_jio = abap_true. IF gw_flgmfg =
    abap_true. DELETE gt_zsce_shortage_gt WHERE mfrgr IN s_mfgrp\[\]. "
    IF select option is blank to del RNM data. ELSE. DELETE
    gt_zsce_shortage_gt WHERE mfrgr NOT IN s_mfgrp\[\]. ENDIF. ELSE.
    DELETE gt_zsce_shortage_gt WHERE mfrgr NOT IN s_mfgrp\[\]. ENDIF.

    ENDMETHOD. "filter_qwik_shipment

    METHOD process_fcpl_trans.

    TYPES: BEGIN OF lty_log, unq_ref_no TYPE zunq_ref_no, invoice TYPE
    zinvoice1, status TYPE string, END OF lty_log,

             BEGIN OF lty_bkpf,
             bukrs TYPE bukrs,
             belnr TYPE belnr_d,
             gjahr TYPE gjahr,
             xblnr TYPE xblnr1,
             END OF lty_bkpf.

    TYPES : BEGIN OF lty_inv_urefno, lifnr TYPE zsce_shortage_gt-lifnr,
    zzserv_plant TYPE zsce_shortage_gt-zzserv_plant, unique_ref_no TYPE
    zsce_shortage_gt-unique_ref_no, END OF lty_inv_urefno. TYPES :BEGIN
    OF lty_val_doc, vbeln TYPE vbeln_vf, fkart TYPE fkart, bstnk_vf TYPE
    bstkd, fksto TYPE fksto, END OF lty_val_doc. DATA:lt_inv_urefno TYPE
    TABLE OF lty_inv_urefno, lt_inv_urefno_tmp TYPE TABLE OF
    lty_inv_urefno, lt_val_doc TYPE STANDARD TABLE OF lty_val_doc,
    lw_val_doc TYPE lty_val_doc. DATA lw_inv_urefno TYPE lty_inv_urefno.

    DATA: lt_final TYPE TABLE OF lty_final, lw_final TYPE lty_final,

-        lw_final1        TYPE          lty_final,
            lt_sel_row       TYPE TABLE OF lvc_s_row,
            lw_sel_row       LIKE LINE OF  lt_sel_row,
            lt_sel_shortage  TYPE TABLE OF lty_final,

-        lt_shortage_temp TYPE TABLE OF lty_final,
            lw_net_value     TYPE          bapikbetr,
            lw_tabix         TYPE          sy-tabix,
            lw_sel_shortage  TYPE          lty_final,
            lt_bkpf          TYPE TABLE OF lty_bkpf,
            lt_xblnr         TYPE TABLE OF xblnr1,
            lw_bkpf          TYPE          lty_bkpf,
            lw_flag          TYPE          char1,
            lw_lock_flag     TYPE          char1,
            lt_billingdatain TYPE STANDARD TABLE OF bapivbrk,
            lw_billingdatain TYPE          bapivbrk,
            lt_log           TYPE TABLE OF lty_log,
            lw_log           TYPE          lty_log,
            lt_return        TYPE STANDARD TABLE OF bapiret2,
            lw_return        TYPE                   bapiret2,
            lt_success       TYPE STANDARD TABLE OF bapivbrksuccess,
            lw_success       TYPE                   bapivbrksuccess.

    FIELD-SYMBOLS: `<lfs_final>`{=html} TYPE lty_final,
    `<lfs_shortage>`{=html} TYPE lty_final.

    REFRESH lt_final.

    lt_final = gt_final. SORT lt_final BY lifnr zzserv_plant
    unique_ref_no. DELETE ADJACENT DUPLICATES FROM lt_final COMPARING
    lifnr zzserv_plant unique_ref_no.

    CLEAR lt_inv_urefno.

    LOOP AT lt_final INTO lw_final. lw_inv_urefno-lifnr =
    lw_final-lifnr. lw_inv_urefno-zzserv_plant = lw_final-zzserv_plant.
    lw_inv_urefno-unique_ref_no = lw_final-unique_ref_no. APPEND
    lw_inv_urefno TO lt_inv_urefno. CLEAR lw_inv_urefno. ENDLOOP.

    CLEAR:lt_inv_urefno_tmp. lt_inv_urefno_tmp = lt_inv_urefno. SORT
    lt_inv_urefno_tmp BY unique_ref_no. DELETE lt_inv_urefno_tmp WHERE
    unique_ref_no IS INITIAL. DELETE ADJACENT DUPLICATES FROM
    lt_inv_urefno_tmp COMPARING unique_ref_no. IF lt_inv_urefno_tmp IS
    NOT INITIAL. SELECT vbeln fkart bstnk_vf fksto FROM vbrk CLIENT
    SPECIFIED INTO TABLE lt_val_doc FOR ALL ENTRIES IN lt_inv_urefno_tmp
    WHERE mandt = sy-mandt AND bstnk_vf =
    lt_inv_urefno_tmp-unique_ref_no. IF sy-subrc = 0. SORT lt_val_doc BY
    bstnk_vf. DELETE lt_val_doc WHERE fksto \<\> space. DELETE
    lt_val_doc WHERE fkart \<\> 'YSF2'. ENDIF. ENDIF.

    "@ Get selected row index. IF go_ref_alv IS BOUND. CALL METHOD
    go_ref_alv-\>get_selected_rows IMPORTING et_index_rows = lt_sel_row.
    ENDIF.

    IF lt_sel_row IS INITIAL. MESSAGE 'Please select at least one record
    to process'(043) "#EC NOTEXT TYPE 'S' DISPLAY LIKE 'E'. RETURN.
    ENDIF.

    SORT gt_final BY lifnr zzserv_plant unique_ref_no.

    LOOP AT lt_sel_row INTO lw_sel_row. IF lw_sel_row-rowtype IS
    INITIAL. "If expanded row READ TABLE gt_final INTO lw_final INDEX
    lw_sel_row-index. IF sy-subrc EQ 0. APPEND lw_final TO
    lt_sel_shortage. CLEAR lw_final. ENDIF. ELSE."If collapsed row
    CLEAR: lw_inv_urefno. READ TABLE lt_inv_urefno INTO lw_inv_urefno
    INDEX lw_sel_row-index. IF sy-subrc = 0. READ TABLE gt_final INTO
    lw_final WITH KEY lifnr = lw_inv_urefno-lifnr zzserv_plant =
    lw_inv_urefno-zzserv_plant unique_ref_no =
    lw_inv_urefno-unique_ref_no BINARY SEARCH. IF sy-subrc EQ 0. APPEND
    lw_final TO lt_sel_shortage. CLEAR lw_final. ENDIF. ENDIF. ENDIF.
    CLEAR: lw_sel_row, gw_vendor_plant. ENDLOOP.

    DELETE lt_sel_shortage WHERE invoice1 IS NOT INITIAL.

    CLEAR lw_flag. IF lt_sel_shortage IS NOT INITIAL. SORT gt_final BY
    unique_ref_no. " Added by PEOL_036. SORT lt_sel_shortage BY
    unique_ref_no. DELETE ADJACENT DUPLICATES FROM lt_sel_shortage
    COMPARING unique_ref_no. " EOA LOOP AT lt_sel_shortage ASSIGNING
    `<lfs_shortage>`{=html}.

          CLEAR lw_flag.
          READ TABLE gt_final INTO lw_final WITH KEY unique_ref_no = <lfs_shortage>-unique_ref_no
                                                                    BINARY SEARCH.
          IF sy-subrc EQ 0.
            lw_tabix = sy-tabix.
            LOOP AT gt_final ASSIGNING <lfs_final> FROM lw_tabix.
              IF <lfs_final>-unique_ref_no = lw_final-unique_ref_no.

                IF lw_final-invoice1 IS NOT INITIAL.
                  lw_flag = 'X'.
                  CLEAR lw_net_value.

                  EXIT.
                ENDIF.
                lw_net_value = lw_net_value + <lfs_final>-recovery_val.
              ELSE.
                EXIT.
              ENDIF.
            ENDLOOP.

            IF lw_flag EQ 'X'.
              lw_log-unq_ref_no = <lfs_final>-unique_ref_no.
              CONCATENATE text-020 <lfs_final>-invoice1 INTO lw_log-status SEPARATED BY '-'.
              lw_log-invoice    = <lfs_final>-invoice1.
              APPEND lw_log TO lt_log.
              CLEAR lw_log.
              CONTINUE.
            ENDIF.

-        <lfs_final>-recovery_val = lw_net_value.
            <lfs_final>-recovery_curr = 'INR'.

            lw_billingdatain-bill_date = sy-datum.
            lw_billingdatain-plant     = lw_final-zzserv_plant.
            lw_billingdatain-ship_to   = lw_final-lifnr.
            lw_billingdatain-purch_ord = lw_final-unique_ref_no.
            APPEND lw_billingdatain TO lt_billingdatain.
            CLEAR lw_billingdatain.

            IF lw_net_value LE 0.
              lw_net_value = lw_net_value * -1.
            ENDIF.

            READ TABLE lt_val_doc INTO lw_val_doc WITH KEY  bstnk_vf = lw_final-unique_ref_no
                                                  BINARY SEARCH.
            IF sy-subrc = 0.
              <lfs_shortage>-invoice1 = lw_val_doc-vbeln.
              APPEND <lfs_shortage>-invoice1 TO lt_xblnr.

              lw_log-unq_ref_no = <lfs_shortage>-unique_ref_no.
              lw_log-status     = 'Success'(044).             "#EC NOTEXT
              lw_log-invoice    =  lw_val_doc-vbeln.
              APPEND lw_log TO lt_log.
              CLEAR lw_log.
            ELSE.

              CALL FUNCTION 'Z_BAPI_BILLINGDOC_CREATEMULT'
                EXPORTING
                  iv_condval    = lw_net_value
                  i_lifnr       = lw_final-lifnr
                TABLES
                  billingdatain = lt_billingdatain
                  return        = lt_return
                  success       = lt_success.

              READ TABLE lt_return INTO lw_return WITH KEY type = 'E'.
              IF sy-subrc EQ 0.
                CALL FUNCTION 'BAPI_TRANSACTION_ROLLBACK'.

                lw_log-unq_ref_no = <lfs_shortage>-unique_ref_no.
                lw_log-status     = lw_return-message.
                APPEND lw_log TO lt_log.
                CLEAR lw_log.

              ELSE.
                READ TABLE lt_success INTO lw_success INDEX 1.
                IF sy-subrc EQ 0 AND lw_success-bill_doc IS NOT INITIAL .
                  CALL FUNCTION 'BAPI_TRANSACTION_COMMIT'
                    EXPORTING
                      wait = 'X'.

                  <lfs_shortage>-invoice1 = lw_success-bill_doc.
                  APPEND <lfs_shortage>-invoice1 TO lt_xblnr.

                  lw_log-unq_ref_no = <lfs_shortage>-unique_ref_no.
                  lw_log-status     = 'Success'(044).         "#EC NOTEXT
                  lw_log-invoice    = lw_success-bill_doc.
                  APPEND lw_log TO lt_log.
                  CLEAR lw_log.
                ENDIF.
              ENDIF.
            ENDIF.
          ENDIF.
          REFRESH: lt_return,lt_success, lt_billingdatain.
          CLEAR: lw_final,lw_net_value,lw_sel_shortage.
        ENDLOOP.

        "@ Fetch accounting document no based on invoice no.
        SORT lt_xblnr BY table_line.
        DELETE lt_xblnr WHERE table_line IS INITIAL.
        DELETE ADJACENT DUPLICATES FROM lt_xblnr COMPARING table_line.
        IF lt_xblnr IS NOT INITIAL.
          SELECT bukrs belnr gjahr xblnr
            FROM bkpf CLIENT SPECIFIED
            INTO TABLE lt_bkpf
            FOR ALL ENTRIES IN lt_xblnr
            WHERE mandt = sy-mandt
            AND   xblnr = lt_xblnr-table_line
            AND   blart = 'RV'.
          IF sy-subrc EQ 0.
            SORT lt_bkpf BY xblnr.
          ENDIF.
        ENDIF.
        REFRESH lt_xblnr.

        SORT: lt_sel_shortage BY unique_ref_no.

        LOOP AT gt_final ASSIGNING <lfs_final> WHERE invoice1 IS INITIAL
                                       AND   account_doc1 IS INITIAL.
          READ TABLE lt_sel_shortage INTO lw_sel_shortage
                                          WITH KEY unique_ref_no = <lfs_final>-unique_ref_no
                                          BINARY SEARCH.
          IF sy-subrc EQ 0.
            <lfs_final>-invoice1 = lw_sel_shortage-invoice1.
            READ TABLE lt_bkpf INTO lw_bkpf WITH KEY xblnr = <lfs_final>-invoice1
                                                  BINARY SEARCH .
            IF sy-subrc EQ 0.
              <lfs_final>-account_doc1 = lw_bkpf-belnr.
            ENDIF.
          ENDIF.
          CLEAR: lw_sel_shortage, lw_bkpf.
        ENDLOOP.

    ENDIF.

\*\* " For Table update - \*\* ( by pwc_159 on 04.04.2018 . CLEAR
lt_final.

    lt_final = gt_final.
    DELETE lt_final WHERE invoice1 IS INITIAL.

    IF lt_final IS NOT INITIAL.
      CLEAR : lw_flag, lw_lock_flag.

      SORT lt_final BY lifnr tknum vbeln bill_doc_no.
      SORT lt_sel_shortage BY unique_ref_no.

      LOOP AT lt_final INTO lw_final WHERE invoice1 IS NOT INITIAL.

        READ TABLE lt_sel_shortage TRANSPORTING NO FIELDS WITH KEY
                                        unique_ref_no = lw_final-unique_ref_no
                                        BINARY SEARCH.
        IF sy-subrc EQ 0.
          UPDATE zsce_shortage_gt SET invoice1 = lw_final-invoice1  " locking is not req
                                   WHERE lifnr = lw_final-lifnr
                                   AND   tknum = lw_final-tknum
                                   AND   vbeln = lw_final-vbeln
                                   AND unique_ref_no = lw_final-unique_ref_no.

-                                 AND   bill_doc_no = lw_final-bill_doc_no.
            IF sy-subrc EQ 0.
              lw_flag = abap_true.
            ENDIF.
          ENDIF.
        ENDLOOP.

        IF lw_lock_flag EQ 'Y'.   " Yes/ NO
          IF lw_flag = abap_true.
            COMMIT WORK AND WAIT.
          ELSE.
            ROLLBACK WORK.
          ENDIF.
        ENDIF.

    ENDIF. CLEAR lt_final. \*\* by pwc_159 on 04.04.2018 ).

    IF go_ref_alv IS BOUND . CALL METHOD
    go_ref_alv-\>refresh_table_display( ). ENDIF.

    IF lt_log IS NOT INITIAL. lcl_road_sr=\>display_log( lt_log = lt_log
    ). ENDIF.

    REFRESH : lt_log.

    ENDMETHOD. "create_inv_fcpl_trans

-   BOC by MSAT_050 on 22.06.2018 16:10:20 METHOD attach_pdf. TYPES:
    BEGIN OF lty_zdmsapp, documenttype TYPE zdmsapp-documenttype,
    documentversion TYPE zdmsapp-documentversion , documentpart TYPE
    zdmsapp-documentpart, statusextern TYPE zdmsapp-statusextern,
    storagecategory TYPE zdmsapp-storagecategory, END OF lty_zdmsapp.
    DATA: lw_path TYPE localfile, lw_file TYPE draw-filep, lw_string
    TYPE string, lw_xline TYPE x, lt_data LIKE TABLE OF lw_xline ,
    lw_dirname TYPE user_dir-dirname, lw_lines TYPE i, lw_filenam TYPE
    string, lw_desc TYPE string, lw_fname1(80), lt_final TYPE TABLE OF
    lty_final,

-        lw_final           TYPE          lty_final,
            lw_wsapplication  TYPE            draw-dappl,
            lw_zdmsapp        TYPE            lty_zdmsapp,
            lw_applcode       TYPE            zdmsapp-applcode,
            lw_doc            TYPE            bapi_doc_draw2,
            lt_drat           TYPE TABLE OF   bapi_doc_drat,
            lw_drat           TYPE            bapi_doc_drat,
            lt_files          TYPE TABLE OF   bapi_doc_files2,
            lw_files          TYPE            bapi_doc_files2,
            lw_return         TYPE            bapiret2,
            lw_draw           TYPE            draw,
            lt_selected_row    TYPE TABLE OF lvc_s_row,
            lw_selected_row    TYPE          lvc_s_row,
            lw_answer          TYPE           char1,
            lw_lifnr           TYPE           lifnr,
            lw_kdgrp           TYPE           kdgrp.

    FIELD-SYMBOLS: `<fs_final>`{=html} TYPE lty_final.

    "@ Get selected reocords CALL METHOD go_ref_alv-\>get_selected_rows
    IMPORTING et_index_rows = lt_selected_row.

    IF lt_selected_row IS INITIAL. MESSAGE 'Please select at least one
    record to process'(043) TYPE 'S' DISPLAY LIKE 'E'. "#EC NOTEXT
    RETURN. ELSE. DESCRIBE TABLE lt_selected_row LINES lw_lines. IF
    lw_lines \<\> 1. MESSAGE 'Select Single Record To Attach
    Invoice'(062) TYPE 'S' DISPLAY LIKE 'E'."#EC NOTEXT RETURN. ENDIF.
    ENDIF.

    LOOP AT lt_selected_row INTO lw_selected_row. IF
    lw_selected_row-rowtype IS INITIAL. READ TABLE gt_final ASSIGNING
    `<fs_final>`{=html} INDEX lw_selected_row-index. IF sy-subrc EQ 0.
    CLEAR lw_kdgrp. " Fetch Customer group SELECT kdgrp INTO lw_kdgrp UP
    TO 1 ROWS FROM vbrk CLIENT SPECIFIED WHERE mandt = sy-mandt AND
    vbeln = `<fs_final>`{=html}-bill_doc_no. ENDSELECT. IF sy-subrc = 0
    AND lw_kdgrp = 'RO'. MESSAGE 'LD Credit Note Should Be Processed
    From R-Delight'(063) TYPE 'S' DISPLAY LIKE 'E'. "#EC NOTEXT RETURN.
    ENDIF. IF `<fs_final>`{=html}-dms_no IS NOT INITIAL. CALL FUNCTION
    'POPUP_TO_CONFIRM' EXPORTING titlebar = 'Invoice Replacement
    Confirmation'(064)"#EC NOTEXT text_question = 'Invoice is Already
    Attached. Do You Want to Overwrite Existing Invoice?'(065) "#EC
    NOTEXT text_button_1 = 'Yes'"#EC NOTEXT text_button_2 = 'No' "#EC
    NOTEXT IMPORTING answer = lw_answer EXCEPTIONS text_not_found = 1
    OTHERS = 2. IF sy-subrc \<\> 0. MESSAGE ID sy-msgid TYPE sy-msgty
    NUMBER sy-msgno WITH sy-msgv1 sy-msgv2 sy-msgv3 sy-msgv4. ENDIF. IF
    lw_answer \<\> '1'. RETURN. ENDIF. ENDIF. CALL FUNCTION
    'CONVERSION_EXIT_ALPHA_INPUT' EXPORTING input =
    `<fs_final>`{=html}-lifnr IMPORTING output = lw_lifnr. CONCATENATE
    lw_lifnr `<fs_final>`{=html}-bill_doc_no INTO lw_filenam SEPARATED
    BY '\_'. CONCATENATE lw_lifnr `<fs_final>`{=html}-bill_doc_no INTO
    lw_desc SEPARATED BY'/'. "Select File CALL FUNCTION 'F4_FILENAME'
    EXPORTING program_name = syst-cprog dynpro_number = syst-dynnr

-           FIELD_NAME    = ' '
              IMPORTING
                file_name     = lw_path.
            lw_file =  lw_path.

            " Get Extension
            CALL FUNCTION 'CV120_DOC_GET_APPL'
                 EXPORTING: pf_dialog = ''
                            pf_file   = lw_file
                 IMPORTING: pfx_dappl = lw_wsapplication..
            lw_string = lw_path.

            IF lw_wsapplication = 'PDF'.
              "Upload File
              CALL FUNCTION 'GUI_UPLOAD'
                EXPORTING
                  filename                = lw_string
                  filetype                = 'BIN'
                TABLES
                  data_tab                = lt_data
                EXCEPTIONS
                  file_open_error         = 1
                  file_read_error         = 2
                  no_batch                = 3
                  gui_refuse_filetransfer = 4
                  invalid_type            = 5
                  no_authority            = 6
                  unknown_error           = 7
                  bad_data_format         = 8
                  header_not_allowed      = 9
                  separator_not_allowed   = 10
                  header_too_long         = 11
                  unknown_dp_error        = 12
                  access_denied           = 13
                  dp_out_of_memory        = 14
                  disk_full               = 15
                  dp_timeout              = 16
                  OTHERS                  = 17.
              IF sy-subrc <> 0.
                MESSAGE ID sy-msgid TYPE sy-msgty NUMBER sy-msgno
                    WITH sy-msgv1 sy-msgv2 sy-msgv3 sy-msgv4.
              ENDIF.

              "Upload file to server
              SELECT  dirname FROM user_dir UP TO 1 ROWS
                              INTO lw_dirname
                              WHERE aliass = 'BDCUSERS'.
              ENDSELECT.                                  "#EC CI_NOFIELD
              IF sy-subrc EQ 0.

                IF lw_dirname CA '/'.
                  CONCATENATE lw_dirname '' lw_filenam  '.PDF' INTO lw_fname1.
                ELSEIF lw_dirname CA '\'.
                  CONCATENATE lw_dirname '' lw_filenam  '.PDF' INTO lw_fname1.
                ENDIF.

                OPEN DATASET lw_fname1 FOR OUTPUT IN BINARY MODE.
                IF sy-subrc = 0.
                  LOOP AT lt_data INTO lw_xline.
                    TRANSFER lw_xline TO lw_fname1.
                  ENDLOOP.
                  CLOSE DATASET lw_fname1.
                ENDIF.

                MOVE 'ZVI' TO lw_applcode.
                SELECT SINGLE documenttype documentversion  documentpart statusextern storagecategory
                  FROM zdmsapp CLIENT SPECIFIED
                  INTO lw_zdmsapp
                 WHERE mandt        EQ sy-mandt
                     AND applcode     EQ lw_applcode.

                IF sy-subrc EQ 0.

    *-Assing data to the BAPIS DMS: Document Data lw_doc-documenttype =
    lw_zdmsapp-documenttype. lw_doc-documentnumber = '*'.
    lw_doc-documentversion = lw_zdmsapp-documentversion.
    lw_doc-documentpart = lw_zdmsapp-documentpart. lw_doc-statusextern =
    'CC'. ENDIF.

                lw_drat-language    = 'E'.
                lw_drat-description = lw_desc.
                APPEND lw_drat TO lt_drat.

                lw_files-storagecategory   = lw_zdmsapp-storagecategory.
                lw_files-wsapplication     = lw_wsapplication.
                lw_files-docfile       = lw_fname1.
                APPEND lw_files TO lt_files.
              ELSE.
                "Server Location is not maintained
                MOVE 'E' TO lw_return-type.
                MOVE 'Server Location is not Maintained'(056)  TO lw_return-message. "#EC NOTEXT
              ENDIF.
              CLEAR: lw_return,lw_draw.
              "Create DMS Document
              CALL FUNCTION 'BAPI_DOCUMENT_CREATE2'
                EXPORTING
                  documentdata         = lw_doc
                  pf_ftp_dest          = 'SAPFTPA'
                  pf_http_dest         = 'SAPHTTPA'
                IMPORTING
                  documenttype         = lw_draw-dokar
                  documentnumber       = lw_draw-doknr
                  documentpart         = lw_draw-doktl
                  documentversion      = lw_draw-dokvr
                  return               = lw_return
                TABLES
                  documentdescriptions = lt_drat
                  documentfiles        = lt_files.
              IF lw_draw-doknr IS NOT INITIAL .
                CALL FUNCTION 'BAPI_TRANSACTION_COMMIT'
                  EXPORTING
                    wait = 'X'.
                <fs_final>-dms_no = lw_draw-doknr.
                "Update DMS Number to DB table
                UPDATE zsce_shortage_gt SET dms_no = lw_draw-doknr
                                        WHERE lifnr       = <fs_final>-lifnr
                                          AND tknum       = <fs_final>-tknum
                                          AND vbeln       = <fs_final>-vbeln
                                          AND bill_doc_no = <fs_final>-bill_doc_no.
                IF sy-subrc = 0.
                  COMMIT WORK.
                  MESSAGE 'Invoice Attached Successfully'(066) TYPE 'S'. "#EC NOTEXT
                ELSE.
                  ROLLBACK WORK.
                ENDIF.
              ENDIF.
              " Delete file
              DELETE DATASET lw_fname1.
            ELSE.
              MESSAGE 'You Can Attach Only PDF File'(067) TYPE 'S' DISPLAY LIKE 'E'. "#EC NOTEXT
            ENDIF.
          ENDIF.
        ENDIF.

    ENDLOOP.

    IF go_ref_alv IS BOUND. go_ref_alv-\>refresh_table_display( ).
    ENDIF. ENDMETHOD. "attach_pdf METHOD hotspot_click. DATA: lw_final
    TYPE lty_final. CASE e_column_id. WHEN 'DMS_NO'. READ TABLE gt_final
    INTO lw_final INDEX e_row_id. IF sy-subrc = 0. CALL FUNCTION
    'DOCUMENT_SHOW_DIRECT' EXPORTING dokar = 'ZVI' doknr =
    lw_final-dms_no dokteil = '000' dokvr = '00' EXCEPTIONS not_found =
    1 no_auth = 2 no_original = 3 OTHERS = 4. IF sy-subrc \<\> 0.
    MESSAGE ID sy-msgid TYPE sy-msgty NUMBER sy-msgno WITH sy-msgv1
    sy-msgv2 sy-msgv3 sy-msgv4. ENDIF. ENDIF. WHEN OTHERS. ENDCASE.
    ENDMETHOD."hotspot_click

    METHOD reverse_ld_inv. DATA: lw_final TYPE lty_final, lt_final TYPE
    TABLE OF lty_final, lt_final_t TYPE TABLE OF lty_final,
    lt_final_temp TYPE TABLE OF lty_final, lt_return TYPE TABLE OF
    bapireturn1, lw_return TYPE bapireturn1, lt_success TYPE TABLE OF
    bapivbrksuccess, lw_success TYPE bapivbrksuccess, lt_success_t TYPE
    TABLE OF bapivbrksuccess, lt_srows TYPE TABLE OF lvc_s\_row,
    lw_srows TYPE lvc_s\_row. TYPES: BEGIN OF lty_error, message TYPE
    char200, END OF lty_error. TYPES: BEGIN OF lty_vbeln, vbeln TYPE
    vbeln_vf, END OF lty_vbeln. DATA: lt_error TYPE TABLE OF lty_error,
    lw_error TYPE lty_error. DATA: lt_zsce_shortage_ld TYPE TABLE OF
    zsce_shortage_gt. DATA: lt_zsce_shortage_1 TYPE TABLE OF
    zsce_shortage_gt. FIELD-SYMBOLS:`<lfs_sce_shortage>`{=html} TYPE
    zsce_shortage_gt, `<lfs_final>`{=html} TYPE lty_final. DATA:lt_vbeln
    TYPE TABLE OF lty_vbeln, lw_vbeln TYPE lty_vbeln, lw_dest TYPE
    char70, lt_vbeln_ld TYPE TABLE OF zsce_ld_vbeln_s, lw_vbeln_ld TYPE
    zsce_ld_vbeln_s. DATA: lv_success TYPE char1. CONSTANTS: lc_x TYPE
    char1 VALUE 'X', lc_qwik_name TYPE rvari_vnam VALUE
    'ZSCM_QWIK_CROSSSERVEER_LD_RFC'. DATA lv_lines TYPE numc5.

    "Get selected rows CLEAR lt_srows. CALL METHOD
    go_ref_alv-\>get_selected_rows IMPORTING et_index_rows =
    lt_srows."if record is not selected, populating error message IF
    lt_srows IS INITIAL. MESSAGE 'Select Record'(068) TYPE 'S' DISPLAY
    LIKE 'E'. "#EC NOTEXT LEAVE SCREEN. ENDIF.

    "Filtering selected rorws from ALV LOOP AT lt_srows INTO lw_srows.
    READ TABLE gt_final INTO lw_final INDEX lw_srows-index. IF sy-subrc
    = 0. APPEND lw_final TO lt_final. CLEAR lw_final. ENDIF. CLEAR :
    lw_srows. ENDLOOP.

    IF gt_final IS NOT INITIAL. CLEAR lt_final_temp. lt_final_temp =
    gt_final. SORT lt_final_temp BY lifnr tknum vbeln bill_doc_no.
    DELETE ADJACENT DUPLICATES FROM lt_final_temp COMPARING lifnr tknum
    vbeln bill_doc_no. ENDIF.

    IF lt_final_temp IS NOT INITIAL. SELECT \* FROM zsce_shortage_gt
    INTO TABLE lt_zsce_shortage_ld FOR ALL ENTRIES IN lt_final_temp
    WHERE lifnr = lt_final_temp-lifnr AND tknum = lt_final_temp-tknum
    AND vbeln = lt_final_temp-vbeln AND bill_doc_no =
    lt_final_temp-bill_doc_no. IF sy-subrc NE 0. CLEAR
    lt_zsce_shortage_ld. ENDIF. ENDIF.

    SELECT SINGLE remarks FROM zlog_stlmntvr CLIENT SPECIFIED INTO
    lw_dest WHERE mandt = sy-mandt AND name = lc_qwik_name AND kschl =
    'H' AND active = abap_true.. IF sy-subrc \<\> 0. CLEAR:lw_dest.
    ENDIF.

    IF p_ucomm = 'LDRV'. "Reversing the LD Credit Note LOOP AT lt_final
    INTO lw_final. CLEAR: lt_return,lt_success.

          IF gw_qwik_flg = abap_true AND p_fril EQ abap_true.

            IF lw_dest IS NOT INITIAL.

              CALL FUNCTION 'Z_SCME_BILLINGDOC_CANCEL1' DESTINATION lw_dest
                EXPORTING
                  im_billingdocument = lw_final-invoice2

-             IM_TESTRUN         =
                  im_no_commit       = lc_x

-             IM_BILLINGDATE     =
                TABLES
                  lt_return          = lt_return
                  lt_success         = lt_success.

              "If Error in Reversal for any document,populating in return table
              READ TABLE lt_return INTO lw_return WITH KEY type = 'E'.
              IF sy-subrc = 0.
                lw_error-message = lw_return-message.
                APPEND lw_error TO lt_error.
                CLEAR lw_error.
              ENDIF.
            ENDIF.
          ELSE.

            CALL FUNCTION 'BAPI_BILLINGDOC_CANCEL1'
              EXPORTING
                billingdocument = lw_final-invoice2
                no_commit       = lc_x "'X'
              TABLES
                return          = lt_return
                success         = lt_success.

            "If Error in Reversal for any document,populating in return table
            READ TABLE lt_return INTO lw_return WITH KEY type = 'E'.
            IF sy-subrc NE 0.
              CALL FUNCTION 'BAPI_TRANSACTION_COMMIT'
                EXPORTING
                  wait = lc_x." 'X'.
            ELSE.
              CALL FUNCTION 'BAPI_TRANSACTION_ROLLBACK'.
              lw_error-message = lw_return-message.
              APPEND lw_error TO lt_error.
              CLEAR lw_error.
            ENDIF.

          ENDIF.


          READ TABLE lt_success INTO lw_success
               WITH KEY ref_doc = lw_final-invoice2.
          IF sy-subrc = 0.
            APPEND lw_success TO lt_success_t.
            CLEAR lw_success.
          ENDIF.
        ENDLOOP.

        IF gt_final IS NOT INITIAL.
          lt_final_t = gt_final.
          SORT lt_final_t BY invoice2.
          DELETE lt_final_t WHERE invoice2 IS INITIAL.
          DELETE ADJACENT DUPLICATES FROM lt_final_t COMPARING invoice2.
        ENDIF.
        IF gw_qwik_flg = abap_true AND p_fril EQ abap_true.
          IF lw_dest IS NOT INITIAL.

            CALL FUNCTION 'Z_SCE_QWIK_LD_DATA' DESTINATION lw_dest
              EXPORTING
                it_final = lt_final_t
                i_inv_2  = abap_true
              IMPORTING
                et_vbeln = lt_vbeln_ld.
            lt_vbeln = lt_vbeln_ld.
            SORT lt_vbeln BY vbeln.

          ENDIF.
        ELSE.
          IF lt_final_t IS NOT INITIAL.
            SELECT vbeln FROM vbrk INTO TABLE lt_vbeln
                   FOR ALL ENTRIES IN lt_final_t
                   WHERE vbeln = lt_final_t-invoice2
                          AND fksto = lc_x."'X'.
            IF sy-subrc = 0.
              SORT lt_vbeln BY vbeln.
            ENDIF.
          ENDIF.
        ENDIF.

        UNASSIGN <lfs_sce_shortage>.
        SORT lt_success_t BY ref_doc.
        LOOP AT lt_zsce_shortage_ld ASSIGNING <lfs_sce_shortage>.
          READ TABLE lt_success_t INTO lw_success
                WITH KEY ref_doc = <lfs_sce_shortage>-invoice2 BINARY SEARCH.
          IF sy-subrc = 0.
            READ TABLE lt_vbeln INTO lw_vbeln
                WITH KEY vbeln = <lfs_sce_shortage>-invoice2 BINARY SEARCH.
            IF sy-subrc = 0.
              <lfs_sce_shortage>-invoice2 = ' '.
              APPEND <lfs_sce_shortage> TO lt_zsce_shortage_1.
            ENDIF.
          ENDIF.
        ENDLOOP.

        UNASSIGN <lfs_sce_shortage>.
        LOOP AT lt_zsce_shortage_1 ASSIGNING <lfs_sce_shortage>.

          CALL FUNCTION 'ENQUEUE_EZ_ZSCE_SHORTAGE'
            EXPORTING
              mode_zsce_shortage_gt = 'E'
              mandt                 = sy-mandt
              lifnr                 = <lfs_sce_shortage>-lifnr
              tknum                 = <lfs_sce_shortage>-tknum
              vbeln                 = <lfs_sce_shortage>-vbeln
              bill_doc_no           = <lfs_sce_shortage>-bill_doc_no
            EXCEPTIONS
              foreign_lock          = 1
              system_failure        = 2
              OTHERS                = 3.
          IF sy-subrc = 0.
            UPDATE zsce_shortage_gt  CLIENT SPECIFIED
               SET invoice2 = <lfs_sce_shortage>-invoice2
                    WHERE lifnr = <lfs_sce_shortage>-lifnr
                      AND tknum = <lfs_sce_shortage>-tknum
                      AND vbeln = <lfs_sce_shortage>-vbeln
                      AND bill_doc_no = <lfs_sce_shortage>-bill_doc_no .
            IF sy-subrc = 0.
              lv_success = abap_true.
            ENDIF.

            CALL FUNCTION 'DEQUEUE_EZ_ZSCE_SHORTAGE'
              EXPORTING
                mode_zsce_shortage_gt = 'E'
                mandt                 = sy-mandt
                lifnr                 = <lfs_sce_shortage>-lifnr
                tknum                 = <lfs_sce_shortage>-tknum
                vbeln                 = <lfs_sce_shortage>-vbeln
                bill_doc_no           = <lfs_sce_shortage>-bill_doc_no.
          ENDIF.
        ENDLOOP.

    ELSEIF p_ucomm = 'LRV2'. "Reversing the LD Credit Note LOOP AT
    lt_final INTO lw_final. CLEAR: lt_return,lt_success.

-      IF gw_qwik_flg = abap_true AND p_fril EQ abap_true.

-        IF lw_dest IS NOT INITIAL.

-   

-          CALL FUNCTION 'Z_SCME_BILLINGDOC_CANCEL1' DESTINATION lw_dest

-            EXPORTING

-              im_billingdocument = lw_final-fcpl_by_ril

    \*\* IM_TESTRUN =

-              im_no_commit       = lc_x

    \*\* IM_BILLINGDATE =

-            TABLES

-              lt_return          = lt_return

-              lt_success         = lt_success.

-          READ TABLE lt_return INTO lw_return WITH KEY type = 'E'.

-          IF sy-subrc = 0.

-            lw_error-message = lw_return-message.

-            APPEND lw_error TO lt_error.

-            CLEAR lw_error.

-          ENDIF.

-        ENDIF.

-      ELSE.

          CALL FUNCTION 'BAPI_BILLINGDOC_CANCEL1'
            EXPORTING
              billingdocument = lw_final-fcpl_by_ril
              no_commit       = lc_x "'X'
            TABLES
              return          = lt_return
              success         = lt_success.

          "If Error in Reversal for any document,populating in return table
          READ TABLE lt_return INTO lw_return WITH KEY type = 'E'.
          IF sy-subrc NE 0.
            CALL FUNCTION 'BAPI_TRANSACTION_COMMIT'
              EXPORTING
                wait = lc_x. "'X'.
          ELSE.
            CALL FUNCTION 'BAPI_TRANSACTION_ROLLBACK'.
            lw_error-message = lw_return-message.
            APPEND lw_error TO lt_error.
            CLEAR lw_error.
          ENDIF.

-      ENDIF.

          READ TABLE lt_success INTO lw_success
               WITH KEY ref_doc = lw_final-fcpl_by_ril.
          IF sy-subrc = 0.
            APPEND lw_success TO lt_success_t.
            CLEAR lw_success.
          ENDIF.
        ENDLOOP.

        IF lt_final IS NOT INITIAL.
          lt_final_t = gt_final.
          SORT lt_final_t BY fcpl_by_ril.
          DELETE lt_final_t WHERE fcpl_by_ril IS INITIAL.
          DELETE ADJACENT DUPLICATES FROM lt_final_t COMPARING fcpl_by_ril.
        ENDIF.

-    IF gw_qwik_flg = abap_true AND p_fril EQ abap_true.

-      IF lw_dest IS NOT INITIAL.

-   

-        CALL FUNCTION 'Z_SCE_QWIK_LD_DATA' DESTINATION lw_dest

-          EXPORTING

-            it_final     = lt_final_t

-            i_inv_fc_ril = abap_true

-          IMPORTING

-            et_vbeln     = lt_vbeln_ld.

-        lt_vbeln = lt_vbeln_ld.

-        SORT lt_vbeln BY vbeln.

-      ENDIF.

-    ELSE.
        IF lt_final_t IS NOT INITIAL.
          SELECT vbeln FROM vbrk INTO TABLE lt_vbeln
                 FOR ALL ENTRIES IN lt_final_t
                 WHERE vbeln = lt_final_t-fcpl_by_ril
                        AND fksto = lc_x ."'X'.
          IF sy-subrc = 0.
            SORT lt_vbeln BY vbeln.
          ENDIF.
        ENDIF.

-    ENDIF.

        UNASSIGN <lfs_sce_shortage>.
        SORT lt_success_t BY ref_doc.
        LOOP AT lt_zsce_shortage_ld ASSIGNING <lfs_sce_shortage>.
          READ TABLE lt_success_t INTO lw_success
                WITH KEY ref_doc = <lfs_sce_shortage>-fcpl_by_ril BINARY SEARCH.
          IF sy-subrc = 0.
            READ TABLE lt_vbeln INTO lw_vbeln
                WITH KEY vbeln = <lfs_sce_shortage>-fcpl_by_ril BINARY SEARCH.
            IF sy-subrc = 0.
              <lfs_sce_shortage>-fcpl_by_ril = ' '.
              IF gw_qwik_flg = abap_true AND p_fril EQ abap_true.
                <lfs_sce_shortage>-fi_doc1 = ' '.
              ENDIF.
              APPEND <lfs_sce_shortage> TO lt_zsce_shortage_1.
            ENDIF.
          ENDIF.
        ENDLOOP.

        UNASSIGN <lfs_sce_shortage>.
        LOOP AT lt_zsce_shortage_1 ASSIGNING <lfs_sce_shortage>.

          CALL FUNCTION 'ENQUEUE_EZ_ZSCE_SHORTAGE'
            EXPORTING
              mode_zsce_shortage_gt = 'E'
              mandt                 = sy-mandt
              lifnr                 = <lfs_sce_shortage>-lifnr
              tknum                 = <lfs_sce_shortage>-tknum
              vbeln                 = <lfs_sce_shortage>-vbeln
              bill_doc_no           = <lfs_sce_shortage>-bill_doc_no
            EXCEPTIONS
              foreign_lock          = 1
              system_failure        = 2
              OTHERS                = 3.
          IF sy-subrc = 0.
            UPDATE zsce_shortage_gt  CLIENT SPECIFIED
               SET fcpl_by_ril = <lfs_sce_shortage>-fcpl_by_ril
                    WHERE lifnr = <lfs_sce_shortage>-lifnr
                      AND tknum = <lfs_sce_shortage>-tknum
                      AND vbeln = <lfs_sce_shortage>-vbeln
                      AND bill_doc_no = <lfs_sce_shortage>-bill_doc_no .
            IF sy-subrc = 0.
              lv_success = abap_true.
            ENDIF.

            CALL FUNCTION 'DEQUEUE_EZ_ZSCE_SHORTAGE'
              EXPORTING
                mode_zsce_shortage_gt = 'E'
                mandt                 = sy-mandt
                lifnr                 = <lfs_sce_shortage>-lifnr
                tknum                 = <lfs_sce_shortage>-tknum
                vbeln                 = <lfs_sce_shortage>-vbeln
                bill_doc_no           = <lfs_sce_shortage>-bill_doc_no.
          ENDIF.
        ENDLOOP.

    ELSEIF p_ucomm = 'CCRV' OR p_ucomm = 'LCR2'.

        "Reversing the LD Credit Note
        LOOP AT lt_final INTO lw_final.
          CLEAR: lt_return,lt_success.

          IF gw_qwik_flg = abap_true AND p_rcust EQ abap_true
                                     AND p_ucomm = 'CCRV'.
            IF lw_dest IS NOT INITIAL.
              CALL FUNCTION 'Z_SCME_BILLINGDOC_CANCEL1' DESTINATION lw_dest
                EXPORTING
                  im_billingdocument = lw_final-invoice3

-             IM_TESTRUN         =
                  im_no_commit       = lc_x

-             IM_BILLINGDATE     =
                TABLES
                  lt_return          = lt_return
                  lt_success         = lt_success.

              "If Error in Reversal for any document,populating in return table
              READ TABLE lt_return INTO lw_return WITH KEY type = 'E'.
              IF sy-subrc = 0.
                lw_error-message = lw_return-message.
                APPEND lw_error TO lt_error.
                CLEAR lw_error.
              ENDIF.
            ENDIF.
          ELSE.

            CALL FUNCTION 'BAPI_BILLINGDOC_CANCEL1'
              EXPORTING
                billingdocument = lw_final-invoice3
                no_commit       = lc_x"'X'
              TABLES
                return          = lt_return
                success         = lt_success.

            "If Error in Reversal for any document,populating in return table
            READ TABLE lt_return INTO lw_return WITH KEY type = 'E'.
            IF sy-subrc NE 0.
              CALL FUNCTION 'BAPI_TRANSACTION_COMMIT'
                EXPORTING
                  wait = lc_x."'X'.
            ELSE.
              CALL FUNCTION 'BAPI_TRANSACTION_ROLLBACK'.
              lw_error-message = lw_return-message.
              APPEND lw_error TO lt_error.
              CLEAR lw_error.
            ENDIF.
          ENDIF.

          READ TABLE lt_success INTO lw_success
               WITH KEY ref_doc = lw_final-invoice3.
          IF sy-subrc = 0.
            APPEND lw_success TO lt_success_t.
            CLEAR lw_success.
          ENDIF.
        ENDLOOP.

        IF gt_final IS NOT INITIAL.
          lt_final_t = gt_final.
          SORT lt_final_t BY invoice3.
          DELETE lt_final_t WHERE invoice3 IS INITIAL.
          DELETE ADJACENT DUPLICATES FROM lt_final_t COMPARING invoice3.
        ENDIF.

        IF lt_final_t IS NOT INITIAL.

          IF gw_qwik_flg = abap_true AND p_rcust EQ abap_true
                                     AND p_ucomm = 'CCRV'.
            IF lw_dest IS NOT INITIAL.

              CALL FUNCTION 'Z_SCE_QWIK_LD_DATA' DESTINATION lw_dest
                EXPORTING
                  it_final = lt_final_t
                  i_inv_3  = abap_true
                IMPORTING
                  et_vbeln = lt_vbeln_ld.
              lt_vbeln = lt_vbeln_ld.
              SORT lt_vbeln BY vbeln.
            ENDIF.
          ELSE.
            SELECT vbeln FROM vbrk INTO TABLE lt_vbeln
                   FOR ALL ENTRIES IN lt_final_t
                   WHERE vbeln = lt_final_t-invoice3
                          AND fksto = lc_x ."'X'.
            IF sy-subrc = 0.
              SORT lt_vbeln BY vbeln.
            ENDIF.
          ENDIF.
        ENDIF.

        UNASSIGN <lfs_sce_shortage>.
        SORT lt_success_t BY ref_doc.
        LOOP AT lt_zsce_shortage_ld ASSIGNING <lfs_sce_shortage>.
          READ TABLE lt_success_t INTO lw_success
                WITH KEY ref_doc = <lfs_sce_shortage>-invoice3 BINARY SEARCH.
          IF sy-subrc = 0.
            READ TABLE lt_vbeln INTO lw_vbeln
                WITH KEY vbeln = <lfs_sce_shortage>-invoice3 BINARY SEARCH.
            IF sy-subrc = 0.
              <lfs_sce_shortage>-invoice3 = ' '.
              APPEND <lfs_sce_shortage> TO lt_zsce_shortage_1.
            ENDIF.
          ENDIF.
        ENDLOOP.

        UNASSIGN <lfs_sce_shortage>.
        LOOP AT lt_zsce_shortage_1 ASSIGNING <lfs_sce_shortage>.

          CALL FUNCTION 'ENQUEUE_EZ_ZSCE_SHORTAGE'
            EXPORTING
              mode_zsce_shortage_gt = 'E'
              mandt                 = sy-mandt
              lifnr                 = <lfs_sce_shortage>-lifnr
              tknum                 = <lfs_sce_shortage>-tknum
              vbeln                 = <lfs_sce_shortage>-vbeln
              bill_doc_no           = <lfs_sce_shortage>-bill_doc_no
            EXCEPTIONS
              foreign_lock          = 1
              system_failure        = 2
              OTHERS                = 3.
          IF sy-subrc = 0.
            UPDATE zsce_shortage_gt  CLIENT SPECIFIED
               SET invoice3 = <lfs_sce_shortage>-invoice3
                    WHERE lifnr = <lfs_sce_shortage>-lifnr
                      AND tknum = <lfs_sce_shortage>-tknum
                      AND vbeln = <lfs_sce_shortage>-vbeln
                      AND bill_doc_no = <lfs_sce_shortage>-bill_doc_no .
            IF sy-subrc = 0.
              lv_success = abap_true.
            ENDIF.

            CALL FUNCTION 'DEQUEUE_EZ_ZSCE_SHORTAGE'
              EXPORTING
                mode_zsce_shortage_gt = 'E'
                mandt                 = sy-mandt
                lifnr                 = <lfs_sce_shortage>-lifnr
                tknum                 = <lfs_sce_shortage>-tknum
                vbeln                 = <lfs_sce_shortage>-vbeln
                bill_doc_no           = <lfs_sce_shortage>-bill_doc_no.
          ENDIF.
        ENDLOOP.

    ------------------------------------------------------------------------

    ELSEIF p_ucomm = 'LCRV'. "Reversing the LD Credit Note LOOP AT
    lt_final INTO lw_final. CLEAR: lt_return,lt_success. CALL FUNCTION
    'BAPI_BILLINGDOC_CANCEL1' EXPORTING billingdocument =
    lw_final-invoice1 no_commit = lc_x"'X' TABLES return = lt_return
    success = lt_success.

          "If Error in Reversal for any document,populating in return table
          READ TABLE lt_return INTO lw_return WITH KEY type = 'E'.
          IF sy-subrc NE 0.
            CALL FUNCTION 'BAPI_TRANSACTION_COMMIT'
              EXPORTING
                wait = lc_x. "'X'.

          ELSE.
            CALL FUNCTION 'BAPI_TRANSACTION_ROLLBACK'.
            lw_error-message = lw_return-message.
            APPEND lw_error TO lt_error.
            CLEAR lw_error.
          ENDIF.

          READ TABLE lt_success INTO lw_success
               WITH KEY ref_doc = lw_final-invoice1.
          IF sy-subrc = 0.
            APPEND lw_success TO lt_success_t.
            CLEAR lw_success.
          ENDIF.
        ENDLOOP.

        IF lt_final IS NOT INITIAL.
          lt_final_t = lt_final.
          SORT lt_final_t BY invoice1.
          DELETE lt_final_t WHERE invoice1 IS INITIAL.
          DELETE ADJACENT DUPLICATES FROM lt_final_t COMPARING invoice1.
        ENDIF.
        IF lt_final_t IS NOT INITIAL.
          SELECT vbeln FROM vbrk INTO TABLE lt_vbeln
                 FOR ALL ENTRIES IN lt_final_t
                 WHERE vbeln = lt_final_t-invoice1
                        AND fksto = lc_x ."'X'.
          IF sy-subrc = 0.
            SORT lt_vbeln BY vbeln.
          ENDIF.
        ENDIF.

        UNASSIGN <lfs_sce_shortage>.
        SORT lt_success_t BY ref_doc.
        LOOP AT lt_zsce_shortage_ld ASSIGNING <lfs_sce_shortage>.
          READ TABLE lt_success_t INTO lw_success
                WITH KEY ref_doc = <lfs_sce_shortage>-invoice1 BINARY SEARCH.
          IF sy-subrc = 0.
            READ TABLE lt_vbeln INTO lw_vbeln
                WITH KEY vbeln = <lfs_sce_shortage>-invoice1 BINARY SEARCH.
            IF sy-subrc = 0.
              <lfs_sce_shortage>-invoice1 = ' '.
              APPEND <lfs_sce_shortage> TO lt_zsce_shortage_1.
            ENDIF.
          ENDIF.
        ENDLOOP.

        UNASSIGN <lfs_sce_shortage>.
        LOOP AT lt_zsce_shortage_1 ASSIGNING <lfs_sce_shortage>.
          CALL FUNCTION 'ENQUEUE_EZ_ZSCE_SHORTAGE'
            EXPORTING
              mode_zsce_shortage_gt = 'E'
              mandt                 = sy-mandt
              lifnr                 = <lfs_sce_shortage>-lifnr
              tknum                 = <lfs_sce_shortage>-tknum
              vbeln                 = <lfs_sce_shortage>-vbeln
              bill_doc_no           = <lfs_sce_shortage>-bill_doc_no
            EXCEPTIONS
              foreign_lock          = 1
              system_failure        = 2
              OTHERS                = 3.
          IF sy-subrc = 0.
            UPDATE zsce_shortage_gt  CLIENT SPECIFIED
               SET invoice1 = <lfs_sce_shortage>-invoice1
                    WHERE lifnr = <lfs_sce_shortage>-lifnr
                      AND tknum = <lfs_sce_shortage>-tknum
                      AND vbeln = <lfs_sce_shortage>-vbeln
                      AND bill_doc_no = <lfs_sce_shortage>-bill_doc_no .
            IF sy-subrc = 0.
              lv_success = abap_true.
            ENDIF.

            CALL FUNCTION 'DEQUEUE_EZ_ZSCE_SHORTAGE'
              EXPORTING
                mode_zsce_shortage_gt = 'E'
                mandt                 = sy-mandt
                lifnr                 = <lfs_sce_shortage>-lifnr
                tknum                 = <lfs_sce_shortage>-tknum
                vbeln                 = <lfs_sce_shortage>-vbeln
                bill_doc_no           = <lfs_sce_shortage>-bill_doc_no.
          ENDIF.
        ENDLOOP.

------------------------------------------------------------------------

    ENDIF.

    IF lv_success = abap_true.
      COMMIT WORK AND WAIT.
    ELSE.
      ROLLBACK WORK.
    ENDIF.

    IF p_ucomm = 'LDRV'.
      LOOP AT gt_final ASSIGNING <lfs_final>.
        READ TABLE lt_success_t INTO lw_success
             WITH KEY ref_doc = <lfs_final>-invoice2.
        IF sy-subrc = 0.
          <lfs_final>-invoice2 = ' '.
          <lfs_final>-account_doc2 = ' '.
        ENDIF.
      ENDLOOP.
    ELSEIF p_ucomm = 'LRV2'.
      LOOP AT gt_final ASSIGNING <lfs_final>.
        READ TABLE lt_success_t INTO lw_success
             WITH KEY ref_doc = <lfs_final>-fcpl_by_ril.
        IF sy-subrc = 0.
          <lfs_final>-fcpl_by_ril  = ' '.
          <lfs_final>-account_doc3 = ' '.
        ENDIF.
      ENDLOOP.
    ELSEIF p_ucomm = 'CCRV' OR p_ucomm = 'LCR2'.
      LOOP AT gt_final ASSIGNING <lfs_final>.
        READ TABLE lt_success_t INTO lw_success
             WITH KEY ref_doc = <lfs_final>-invoice3.
        IF sy-subrc = 0.
          <lfs_final>-invoice3  = ' '.
          <lfs_final>-account_doc4 = ' '.
        ENDIF.
      ENDLOOP.
    ELSEIF p_ucomm = 'LCRV'.
      LOOP AT gt_final ASSIGNING <lfs_final>.
        READ TABLE lt_success_t INTO lw_success
              WITH KEY ref_doc = <lfs_final>-invoice1.
        IF sy-subrc = 0.
          <lfs_final>-invoice1 = ' '.
          <lfs_final>-account_doc1 = ' '.
        ENDIF.
      ENDLOOP.
    ENDIF.

    DESCRIBE TABLE lt_error LINES lv_lines.
    IF lt_error IS NOT INITIAL AND lv_lines GT 1.
      MESSAGE 'Few of the documents not cancelled,check document'(070) TYPE 'S' DISPLAY LIKE 'E'. "#EC NOTEXT
      LEAVE SCREEN.
    ELSEIF  lt_error IS NOT INITIAL AND lv_lines EQ 1.
      MESSAGE 'Document not cancelled, Check Document'(071) TYPE 'S' DISPLAY LIKE 'E'. "#EC NOTEXT
      LEAVE SCREEN.
    ELSEIF lt_error IS INITIAL .
      MESSAGE'Reversed Successfully'(072) TYPE 'S'.         "#EC NOTEXT
    ENDIF.

    CALL METHOD go_ref_alv->refresh_table_display.

ENDMETHOD. "reverse_ld_inv

ENDCLASS. "lcl_road_sr IMPLEMENTATION
