MY_STACK SEGMENT PARA STACK 'STACK'
    DW 1000h DUP(?)
MY_STACK ENDS

DATA SEGMENT PARA PUBLIC 'DATA'

    csv_prefix      DB      'Input Word,'
    csv_prefix_len  DW      11
    csv_suffix      DB      'Best Match', 13, 10
    csv_suffix_len  DW      12
    saved_msg       DB      13, 10, 'The similarity matrix is saved in result.csv', 13, 10, 'Exiting...', 13, 10, '$'
    dict_file_ptr   DW      0
    err_first_msg   DB      13,10,'ERROR: cannot open first file',13,10,'$'
    err_dict_msg    DB      13,10,'ERROR: cannot open dictionary file',13,10,'$'
    err_read1_msg   DB      13,10,'ERROR: cannot read first file',13,10,'$'
    err_read2_msg   DB      13,10,'ERROR: cannot read dictionary file',13,10,'$'
    err_out_msg     DB      13,10,'ERROR: cannot create result.csv',13,10,'$'
    err_input_msg   DB      13,10,'ERROR: invalid input. Use: w2c.txt dict.txt',13,10,'$'
    str1_buf        DB      65, 0, 65 DUP(0) ; Buffer for String A
    str2_buf        DB      65, 0, 65 DUP(0) ; Buffer for String B
    result          DB      ' ', ' ', 13, 10, '$' ; A string to hold final printable number
    newline         DB      13, 10 , '$'
    menu_buf        DB      6, 0, 5 DUP(0)
    menu_prompt     DB      'Choose operating mode:', 13, 10, 'intr [Interactive]', 13, 10, 'stat [Statistical]', 13, 10, 'tri [Triangle Inequation]', 13, 10, '$'
    intr_prompt     DB      13, 10, 'Input two words separated by ENTER or input Q to quit:', 13, 10, '$'
    file_buf        DB      3000 DUP(0)
    file_handle     DW      0
    dict_buf        DB      3000 DUP(0)
    dict_handle     DW      0
    stat_prompt     DB      'Input two file name (words to check, dictionary) in order, separated by space:', 13, 10, '$'
    stat_buf        DB      100, 0, 101 DUP(0) ; Buffer for the two file names in statistics mode
    res_filename    DB     'result.csv', 0
    out_handle      DW      0
    row_buffer      DB      3000 DUP(0) 
    best_score      DB      0
    best_word_ptr   DW      0
    tri_str1        DB      65, 0, 65 DUP(0)
    tri_str2        DB      65, 0, 65 DUP(0)
    tri_str3        DB      65, 0, 65 DUP(0)
    tri_prompt      DB      13, 10, 'Input three words separated by ENTER or input Q to quit:', 13, 10, '$'
    tri_msg_dist    DB      13, 10, 'Pairwise Levenshtein distances', 13, 10, '$'
    tri_msg_ineq    DB      'Triangle inequalities', 13, 10, '$'
    tri_lev_open    DB      'lev(', '$'
    tri_comma_space DB      ', ', '$'
    tri_close       DB      ')', '$'
    tri_equal       DB      ' = ', '$'
    tri_leq         DB      ' <= ', '$'
    tri_plus        DB      ' + ', '$'
    tri_colon_space DB      ': ', '$'
    tri_dash        DB      ' - ', '$'
    tri_tmp         DW      0
    tri_sum         DW      0
    d12             DW      0 ; lev(str1, str2)
    d13             DW      0 ; lev(str1, str3)
    d23             DW      0 ; lev(str2, str3)
    true_msg        DB      'TRUE', 13, 10, '$'
    false_msg       DB      'FALSE', 13, 10, '$'
DATA ENDS

; Macro declaration zone
INCLUDE maclib.asm
; End of macro declaration zone

CODE SEGMENT PARA PUBLIC 'CODE'
ASSUME CS:CODE, DS:DATA

; Near procedures declaration zone
INCLUDE proclib.asm
; End of near procedures declaration zone

START PROC FAR

    ; Data Segment Initialization
    MOV AX, DATA
    MOV DS, AX
    MOV ES, AX

START_MENU:
    PUSH OFFSET menu_prompt
    CALL PRINT_STRING_P
    PUSH OFFSET menu_buf
    CALL READ_STRING_P
    MOV AL, [menu_buf + 2] ; Grab the first letter typed

    CMP AL, 'i'
    JNE NOT_INTERACTIVE
    CALL INTERACTIVE_MODE
    JMP EXIT_PROGRAM
NOT_INTERACTIVE:

    CMP AL, 's'
    JNE NOT_STATISTICS
    JMP CALL_STAT_MODE

NOT_STATISTICS:

    CMP  AL, 't'
    JNE NOT_TRIANGLE
    JMP CALL_TRI_MODE

NOT_TRIANGLE:

    JMP START_MENU

CALL_STAT_MODE:

    CALL STATISTICS_MODE
    JMP EXIT_PROGRAM

CALL_TRI_MODE:

    CALL TRIANGLE_MODE
    JMP EXIT_PROGRAM

EXIT_PROGRAM:
    EXIT_TO_DOS 0
START ENDP

CODE ENDS
END START
