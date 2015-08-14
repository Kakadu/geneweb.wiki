3.

    #!/usr/bin/env sh
    
    SERVER="http://localhost:2317/grimaldi"
    CURL="curl 'http://localhost:2317/grimaldi' -H 'Origin: http://localhost:2317' -H 'Accept-Encoding: gzip, deflate' -H 'Accept-Language: en-US,en;q=0.8,ru;q=0.6,fr;q=0.4,zh;q=0.2' -H 'User-Agent: Mozilla/5.0 (X11; Linux i686) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/44.0.2403.89 Safari/537.36' -H 'HTTPS: 1' -H 'Content-Type: application/x-www-form-urlencoded' -H 'Accept: text/html,application/xhtml+xml,application/xml;q=0.9,image/webp,*/*;q=0.8' -H 'Cache-Control: max-age=0' -H 'Referer: http://localhost:2317/grimaldi' -H 'Connection: keep-alive' -H 'DNT: 1' --data "
    function send() {
      curl $SERVER -s --data "lang=en&digest=5D76537DFB60824481089B96E2BED04C&i=90&m=MOD_IND_OK&first_name=Charles&occ=&surname=DE+POLIGNAC&sex=M&public_name=&image=&qualifier0=&alias0=&first_name_alias0=&surname_alias0=&birth_place=Paris%2C75000%2CParis%2C%C3%8Ele-de-France%2CFRANCE&birth_mm=12&birth_dd=23&birth_yyyy=1824&birth_text=&birth_cal=G&birth_prec=sure&birth_ormonth=&birth_orday=&birth_oryear=&birth_note=&birth_src=&e_name1=%23birt&e_place1=Paris%2C75000%2CParis%2C%C3%8Ele-de-France%2CFRANCE&e_date1_mm=12&e_date1_dd=23&e_date1_yyyy=1824&e_date1_text=&e_date1_cal=G&e_date1_prec=sure&e_date1_ormonth=&e_date1_orday=&e_date1_oryear=&e_note1=&e_src1=&e1_ins_witn0_n=1&\
    bapt_place=&bapt_mm=&bapt_dd=&bapt_yyyy=&bapt_text=&bapt_cal=G&bapt_prec=-&bapt_ormonth=&bapt_orday=&bapt_oryear=&bapt_note=&bapt_src=&e_name2=%23bapt&e_place2=Paris&e_date2_mm=&e_date2_dd=&e_date2_yyyy=&e_date2_text=&e_date2_cal=G&e_date2_prec=-&e_date2_ormonth=&e_date2_orday=&e_date2_oryear=&e_note2=&e_src2=&e2_ins_witn0_n=1&\
    old_death=Death&death_place=Guidel%2C56520%2CMorbihan%2CBretagne%2CFRANCE&death_mm=9&death_dd=9&death_yyyy=1881&death_text=&death_cal=G&death_prec=sure&death_ormonth=&death_orday=&death_oryear=&death_reason=Unspecified&death_note=&death_src=&death=Death&e_name11=%23deat&e_place11=Guidel%2C56520%2CMorbihan%2CBretagne%2CFRANCE&e_date11_mm=9&e_date11_dd=9&e_date11_yyyy=1881&e_date11_text=&e_date11_cal=G&e_date11_prec=sure&e_date11_ormonth=&e_date11_orday=&e_date11_oryear=&e_note11=&e_src11=&e11_ins_witn0_n=1&\
    burial=UnknownBurial&burial_place=&burial_mm=&burial_dd=&burial_yyyy=&burial_text=&burial_cal=G&burial_prec=-&burial_ormonth=&burial_orday=&burial_oryear=&burial_note=&burial_src=&e_name12=%23buri&e_place12=Morbihan%2CBretagne%2CFRANCE&e_date12_mm=9&e_date12_dd=11&e_date12_yyyy=1881&e_date12_text=&e_date12_cal=G&e_date12_prec=-&e_date12_ormonth=&e_date12_orday=&e_date12_oryear=&e_note12=&e_src12=&e12_ins_witn0_n=1&\
    occu=Comte&r1_type=Undef&r1_fath_fn=&r1_fath_occ=&r1_fath_p=create&r1_fath_sn=&r1_moth_fn=&r1_moth_occ=&r1_moth_p=create&r1_moth_sn=&ins_title0_n=1&t_ident1=&t_place1=&t_name1=&t_nth1=&t_date_start1_mm=&t_date_start1_dd=&t_date_start1_yyyy=&t_date_start1_text=&t_date_start1_cal=G&t_date_start1_prec=-&t_date_start1_ormonth=&t_date_start1_orday=&t_date_start1_oryear=&t_date_end1_mm=&t_date_end1_dd=&t_date_end1_yyyy=&t_date_end1_text=&t_date_end1_cal=G&t_date_end1_prec=-&t_date_end1_ormonth=&t_date_end1_orday=&t_date_end1_oryear=&ins_title1_n=1&e_name3=%23awar&e_place3=&e_date3_mm=04&e_date3_dd=24&e_date3_yyyy=1844&e_date3_text=&e_date3_cal=G&e_date3_prec=-&e_date3_ormonth=&e_date3_orday=&e_date3_oryear=&e_note3=&e_src3=&e3_ins_witn0_n=1&\
    e_name4=%23degr&e_place4=&e_date4_mm=04&e_date4_dd=24&e_date4_yyyy=1844&e_date4_text=&e_date4_cal=G&e_date4_prec=-&e_date4_ormonth=&e_date4_orday=&e_date4_oryear=&e_note4=&e_src4=&e4_ins_witn0_n=1&\
    e_name5=%23mser&e_place5=&e_date5_mm=06&e_date5_dd=01&e_date5_yyyy=1844&e_date5_text=&e_date5_cal=G&e_date5_prec=-&e_date5_ormonth=&e_date5_orday=&e_date5_oryear=&e_note5=&e_src5=&e5_ins_witn0_n=1&\
    e_name6=%23demm&e_place6=&e_date6_mm=06&e_date6_dd=01&e_date6_yyyy=1846&e_date6_text=&e_date6_cal=G&e_date6_prec=-&e_date6_ormonth=&e_date6_orday=&e_date6_oryear=&e_note6=&e_src6=&e6_ins_witn0_n=1&\
    e_name7=%23vteb&e_place7=&e_date7_mm=&e_date7_dd=&e_date7_yyyy=&e_date7_text=&e_date7_cal=G&e_date7_prec=-&e_date7_ormonth=&e_date7_orday=&e_date7_oryear=&e_note7=&e_src7=&e7_ins_witn0_n=1&e_name8=%23resi&e_place8=&e_date8_mm=&e_date8_dd=&e_date8_yyyy=1850&e_date8_text=&e_date8_cal=G&e_date8_prec=-&e_date8_ormonth=&e_date8_orday=&e_date8_oryear=&e_note8=&e_src8=&e8_ins_witn0_n=1&\
    e_name9=%23will&e_place9=blah+blah&e_date9_mm=&e_date9_dd=&e_date9_yyyy=&e_date9_text=&e_date9_cal=G&e_date9_prec=-&e_date9_ormonth=&e_date9_orday=&e_date9_oryear=&e_note9=&e_src9=&e9_ins_witn0_n=1&\
    e_name10=%23adhe&e_place10=&e_date10_mm=&e_date10_dd=&e_date10_yyyy=&e_date10_text=&e_date10_cal=G&e_date10_prec=-&e_date10_ormonth=&e_date10_orday=&e_date10_oryear=&e_note10=&e_src10=&e10_ins_witn0_n=1&ins_event13_n=1&access=IfTitles&notes=&src=" --compressed #| grep "Person modified" -A 5 -B 1
    
    }
    
    send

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
