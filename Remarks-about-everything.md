2 . Adding persons to Gimaldi with years of birth. (issue #330)

    #!/usr/bin/env bash
    
    SERVER=localhost:2317/Grimaldi
    
    function add_man() {
             echo -e "\n\tAdding person '$1' '$2'..."
             curl $SERVER -s --data "digest=&m=ADD_FAM_OK&pa1_fn=$1&pa1_occ=&pa1_p=create&pa1_sn=$2&pa1b_mm=&pa1b_dd=&pa1b_yyyy=$3&pa1b_pl=&pa1d_mm=&pa1d_dd=&pa1d_yyyy=&pa1d_pl=&pa1_occupation=&pa2_fn=&pa2_occ=&pa2_p=create&pa2_sn=&pa2b_mm=&pa2b_dd=&pa2b_yyyy=&pa2b_pl=&pa2d_mm=&pa2d_dd=&pa2d_yyyy=&pa2d_pl=&pa2_occupation=&mrel=marr&marr_place=&marr_mm=&marr_dd=&marr_yyyy=&marr_text=&marr_cal=G&marr_prec=-&marr_ormonth=&marr_orday=&marr_oryear=&marr_note=&marr_src=&witn1_fn=&witn1_occ=&witn1_p=create&witn1_sn=&witn1_sex=N&witn2_fn=&witn2_occ=&witn2_p=create&witn2_sn=&witn2_sex=N&div=not_divorced&div_mm=&div_dd=&div_yyyy=&div_text=&div_cal=G&div_prec=-&div_ormonth=&div_orday=&div_oryear=&e_name1=%23marr&e_place1=&e_date1_mm=&e_date1_dd=&e_date1_yyyy=&e_date1_text=&e_date1_cal=G&e_date1_prec=-&e_date1_ormonth=&e_date1_orday=&e_date1_oryear=&e_note1=&e_src1=&e1_ins_witn0_n=1&ins_event1_n=1&comment=&ins_ch0_n=1&ch1_fn=&ch1_occ=&ch1_sn=&ch1_p=create&ch1b_mm=&ch1b_dd=&ch1b_yyyy=&ch1b_pl=&ch1_sex=N&ch1d_mm=&ch1d_dd=&ch1d_yyyy=&ch1d_pl=&ch1_occupation=&ins_ch1_n=1&psrc=&src=" | grep "<body>" -A 3
    
    }
    
    
    function add_parents() {
             echo -e "\n\tAdding parents ( $1 $2 and $3 $4 with ip=$5 )..."
             curl $SERVER -s --data "digest=&ip=$5&m=ADD_FAM_OK&pa1_fn=$1&pa1_occ=&pa1_p=link&pa1_sn=$2&pa1b_mm=&pa1b_dd=&pa1b_yyyy=&pa1b_pl=&pa1d_mm=&pa1d_dd=&pa1d_yyyy=&pa1d_pl=&pa1_occupation=&pa2_fn=$3&pa2_occ=&pa2_p=link&pa2_sn=$4&pa2b_mm=&pa2b_dd=&pa2b_yyyy=&pa2b_pl=&pa2d_mm=&pa2d_dd=&pa2d_yyyy=&pa2d_pl=&pa2_occupation=&mrel=marr&marr_place=&marr_mm=&marr_dd=&marr_yyyy=&marr_text=&marr_cal=G&marr_prec=-&marr_ormonth=&marr_orday=&marr_oryear=&marr_note=&marr_src=&witn1_fn=&witn1_occ=&witn1_p=create&witn1_sn=&witn1_sex=N&witn2_fn=&witn2_occ=&witn2_p=create&witn2_sn=&witn2_sex=N&div=not_divorced&div_mm=&div_dd=&div_yyyy=&div_text=&div_cal=G&div_prec=-&div_ormonth=&div_orday=&div_oryear=&e_name1=%23marr&e_place1=&e_date1_mm=&e_date1_dd=&e_date1_yyyy=&e_date1_text=&e_date1_cal=G&e_date1_prec=-&e_date1_ormonth=&e_date1_orday=&e_date1_oryear=&e_note1=&e_src1=&e1_ins_witn0_n=1&ins_event1_n=1&comment=&ins_ch0_n=1&ch1_fn=$6&ch1_occ=&ch1_sn=Majorsky&ch1_p=link&ch1b_mm=&ch1b_dd=&ch1b_yyyy=&ch1b_pl=&ch1d_mm=&ch1d_dd=&ch1d_yyyy=&ch1d_pl=&ch1_occupation=&ins_ch1_n=1&psrc=&src=" | grep "<body>" -A 8
    
    }
    
    add_man "Piotr"   "Majorsky" 1900 && \
    add_man "Piotr-2" "Majorsky" 1895 && \
    add_man "Piotr-3" "Majorsky" 1901 && \
    add_man "Piotr-4EmptyBirth" "Majorsky" "" && \
    add_man "Piotr-5" "Majorsky" 1885 && \
    add_man "Piotr-6EmptyBirth" "Majorsky" "" &&
    add_parents "John-Henry" Kelly Mary Costello 151 "Piotr"
    add_parents "John-Henry" Kelly Mary Costello 153 "Piotr-2"
    add_parents "John-Henry" Kelly Mary Costello 155 "Piotr-3"
    add_parents "John-Henry" Kelly Mary Costello 157 "Piotr-4EmptyBirth"
    add_parents "John-Henry" Kelly Mary Costello 159 "Piotr-5"
    add_parents "John-Henry" Kelly Mary Costello 161 "Piotr-6EmptyBirth"

----

1 . Adding data for #330 in bash (1st, simplified version)

    #!/usr/bin/env bash
    
    SERVER=localhost:2317/gimaldi
    MAN_FN=John
    MAN_LN=Smith

    function add_man() {
         echo "Adding person '$1' '$2'..."
         curl $SERVER -s --data "digest=&m=ADD_FAM_OK&pa1_fn=$1&pa1_occ=&pa1_p=create&pa1_sn=$2&pa1b_mm=&pa1b_dd=&pa1b_yyyy=&pa1b_pl=&pa1d_mm=&pa1d_dd=&pa1d_yyyy=&pa1d_pl=&pa1_occupation=&pa2_fn=&pa2_occ=&pa2_p=create&pa2_sn=&pa2b_mm=&pa2b_dd=&pa2b_yyyy=&pa2b_pl=&pa2d_mm=&pa2d_dd=&pa2d_yyyy=&pa2d_pl=&pa2_occupation=&mrel=marr&marr_place=&marr_mm=&marr_dd=&marr_yyyy=&marr_text=&marr_cal=G&marr_prec=-&marr_ormonth=&marr_orday=&marr_oryear=&marr_note=&marr_src=&witn1_fn=&witn1_occ=&witn1_p=create&witn1_sn=&witn1_sex=N&witn2_fn=&witn2_occ=&witn2_p=create&witn2_sn=&witn2_sex=N&div=not_divorced&div_mm=&div_dd=&div_yyyy=&div_text=&div_cal=G&div_prec=-&div_ormonth=&div_orday=&div_oryear=&e_name1=%23marr&e_place1=&e_date1_mm=&e_date1_dd=&e_date1_yyyy=&e_date1_text=&e_date1_cal=G&e_date1_prec=-&e_date1_ormonth=&e_date1_orday=&e_date1_oryear=&e_note1=&e_src1=&e1_ins_witn0_n=1&ins_event1_n=1&comment=&ins_ch0_n=1&ch1_fn=&ch1_occ=&ch1_sn=&ch1_p=create&ch1b_mm=&ch1b_dd=&ch1b_yyyy=&ch1b_pl=&ch1_sex=N&ch1d_mm=&ch1d_dd=&ch1d_yyyy=&ch1d_pl=&ch1_occupation=&ins_ch1_n=1&psrc=&src=" | grep "<body>" -A 5
    }
    
    add_man $MAN_FN $MAN_LN
    
    function add_parents() {
          echo "Adding parents ( $1 $2 and $3 $4 )..."
          curl $SERVER -s --data "digest=&ip=151&m=ADD_FAM_OK&pa1_fn=$1&pa1_occ=&pa1_p=link&pa1_sn=$2&pa1b_mm=&pa1b_dd=&pa1b_yyyy=&pa1b_pl=&pa1d_mm=&pa1d_dd=&pa1d_yyyy=&pa1d_pl=&pa1_occupation=&pa2_fn=$3&pa2_occ=&pa2_p=link&pa2_sn=$4&pa2b_mm=&pa2b_dd=&pa2b_yyyy=&pa2b_pl=&pa2d_mm=&pa2d_dd=&pa2d_yyyy=&pa2d_pl=&pa2_occupation=&mrel=marr&marr_place=&marr_mm=&marr_dd=&marr_yyyy=&marr_text=&marr_cal=G&marr_prec=-&marr_ormonth=&marr_orday=&marr_oryear=&marr_note=&marr_src=&witn1_fn=&witn1_occ=&witn1_p=create&witn1_sn=&witn1_sex=N&witn2_fn=&witn2_occ=&witn2_p=create&witn2_sn=&witn2_sex=N&div=not_divorced&div_mm=&div_dd=&div_yyyy=&div_text=&div_cal=G&div_prec=-&div_ormonth=&div_orday=&div_oryear=&e_name1=%23marr&e_place1=&e_date1_mm=&e_date1_dd=&e_date1_yyyy=&e_date1_text=&e_date1_cal=G&e_date1_prec=-&e_date1_ormonth=&e_date1_orday=&e_date1_oryear=&e_note1=&e_src1=&e1_ins_witn0_n=1&ins_event1_n=1&comment=&ins_ch0_n=1&ch1_fn=John&ch1_occ=&ch1_sn=Smith&ch1_p=link&ch1b_mm=&ch1b_dd=&ch1b_yyyy=&ch1b_pl=&ch1d_mm=&ch1d_dd=&ch1d_yyyy=&ch1d_pl=&ch1_occupation=&ins_ch1_n=1&psrc=&src=" | grep "<body>" -A 10
    }
    
    add_parents Carl Majer Margareta BERG

----
