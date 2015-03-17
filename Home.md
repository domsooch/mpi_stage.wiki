

# Commands:

[add_tag](Commands#add_tag), [after](Commands#after), [alias](Commands#alias), [all_except](Commands#all_except), [append_tag](Commands#append_tag), [as_file](Commands#as_file), [balance](Commands#balance), [bigendian_project](Commands#bigendian_project), [blob](Commands#blob), [closure](Commands#closure), [cluster_sort](Commands#cluster_sort), [compute](Commands#compute), [count](Commands#count), [csv_file](Commands#csv_file), [dedupe](Commands#dedupe), [dedupe2](Commands#dedupe2), [dedupe_max](Commands#dedupe_max), [dedupe_min](Commands#dedupe_min), [default](Commands#default), [edit_dist](Commands#edit_dist), [embed](Commands#embed), [embed_execute](Commands#embed_execute), [embed_execute_end](Commands#embed_execute_end), [end](Commands#end), [erase](Commands#erase), [exclude](Commands#exclude), [export_result](Commands#export_result), [_fail](Commands#_fail), [field_colon](Commands#field_colon), [_file](Commands#_file), [file_attribute](Commands#file_attribute), [frequecy](Commands#frequecy), [function](Commands#function), [_generate](Commands#_generate), [gram](Commands#gram), [group_sequence](Commands#group_sequence), [hash](Commands#hash), [hash_buckets](Commands#hash_buckets), [hash_distribute](Commands#hash_distribute), [ignore](Commands#ignore), [in](Commands#in), [index](Commands#index), [initialize](Commands#initialize), [initialize_all](Commands#initialize_all), [intersect](Commands#intersect), [join](Commands#join), [keep](Commands#keep), [local_compute](Commands#local_compute), [local_dedupe](Commands#local_dedupe), [local_group_sequence](Commands#local_group_sequence), [local_index](Commands#local_index), [local_join](Commands#local_join), [local_join_no_sort](Commands#local_join_no_sort), [local_lookup](Commands#local_lookup), [local_print](Commands#local_print), [local_sort](Commands#local_sort), [lookup](Commands#lookup), [macro](Commands#macro), [macro2](Commands#macro2), [macro_m4](Commands#macro_m4), [max_combinations](Commands#max_combinations), [minimum_closure](Commands#minimum_closure), [minus](Commands#minus), [multi_group_sequence](Commands#multi_group_sequence), [new_tag](Commands#new_tag), [_option](Commands#_option), [parallel](Commands#parallel), [parallel_group_sequence](Commands#parallel_group_sequence), [param_add](Commands#param_add), [print](Commands#print), [print_nl](Commands#print_nl), [print_stats](Commands#print_stats), [project](Commands#project), [project2](Commands#project2), [record_number](Commands#record_number), [rename](Commands#rename), [required](Commands#required), [result](Commands#result), [safe](Commands#safe), [sdiff](Commands#sdiff), [select](Commands#select), [sequence](Commands#sequence), [single](Commands#single), [single_result](Commands#single_result), [single_result_to_all](Commands#single_result_to_all), [sort](Commands#sort), [split](Commands#split), [template](Commands#template), [time](Commands#time), [_trace](Commands#_trace), [tselect](Commands#tselect), [type_check](Commands#type_check), [union](Commands#union), [union2](Commands#union2), [union_add](Commands#union_add), [union_add2](Commands#union_add2), [union_end](Commands#union_end), [use](Commands#use), [validate](Commands#validate), [virtual_project](Commands#virtual_project), [while](Commands#while), [while_change](Commands#while_change), [words](Commands#words), 

# Descriptions:

## add_tag:

add_tag  [JSon](Types#JSon)  Expr

desc_add_tag.txt

```Cpp
 //test_add_tag.inp 
/*
test_add_tag.inp
Prototype:
add_tag JSon Expr
*/



``` 

___
## after:

after program } Expr

desc_after.txt

```Cpp
 //test_after.inp 
/*
test_after.inp
Prototype:
after program } Expr
*/



``` 

___
## alias:

alias ID  [SafeOrKeep](Types#SafeOrKeep)  ID

desc_alias.txt

```Cpp
 //test_alias.inp 
/*
test_alias.inp
Prototype:
alias ID SafeOrKeep ID
*/



``` 

___
## all_except:

all_except|PROTOTYPE

desc_all_except.txt

```Cpp
 //test_all_except.inp 
/*
test_all_except.inp
Prototype:
all_except|PROTOTYPE
*/



``` 

___
## append_tag:

append_tag|PROTOTYPE

desc_append_tag.txt

```Cpp
 //test_append_tag.inp 
/*
test_append_tag.inp
Prototype:
append_tag|PROTOTYPE
*/



``` 

___
## as_file:

as_file|PROTOTYPE

desc_as_file.txt

```Cpp
 //test_as_file.inp 
/*
test_as_file.inp
Prototype:
as_file|PROTOTYPE
*/



``` 

___
## balance:

balance  [_Expr](Types#_Expr)

desc_balance.txt

```Cpp
 //test_balance.inp 
/*
test_balance.inp
Prototype:
balance _Expr
*/



``` 

___
## bigendian_project:

bigendian_project [  [ [AttrList](Types#AttrList) 2](Types# [AttrList](Types#AttrList) 2)  ] Expr

desc_bigendian_project.txt

```Cpp
 //test_bigendian_project.inp 
/*
test_bigendian_project.inp
Prototype:
bigendian_project [ AttrList2 ] Expr
*/



``` 

___
## blob:

blob ID STRING_CONST  [BlobBody](Types#BlobBody) 

blob ID STRING_CONST STRING_CONST  [BlobBody](Types#BlobBody) 

blob ID  [BlobBody](Types#BlobBody)

desc_blob.txt

```Cpp
 //test_blob.inp 
/*
test_blob.inp
Prototype:
blob ID STRING_CONST BlobBody
blob ID STRING_CONST STRING_CONST BlobBody
blob ID BlobBody
*/



``` 

___
## closure:

closure  [_Expr](Types#_Expr) 

closure [ NUMBER_CONST ]  [_Expr](Types#_Expr)

desc_closure.txt

```Cpp
 //test_closure.inp 
/*
test_closure.inp
Prototype:
closure _Expr
closure [ NUMBER_CONST ] _Expr
*/



``` 

___
## cluster_sort:

[Hash_buckets](Types#Hash_buckets)  cluster_sort [  [IdList](Types#IdList)  ] [  [IdList](Types#IdList)  ]  [_Expr](Types#_Expr) 

 [Hash_buckets](Types#Hash_buckets)  cluster_sort [  [IdList](Types#IdList)  ] ID  [_Expr](Types#_Expr)

desc_cluster_sort.txt

```Cpp
 //test_cluster_sort.inp 
/*
test_cluster_sort.inp
Prototype:
Hash_buckets cluster_sort [ IdList ] [ IdList ] _Expr
Hash_buckets cluster_sort [ IdList ] ID _Expr
*/



``` 

___
## compute:

[Hash_buckets](Types#Hash_buckets)  compute [  [ [IdList](Types#IdList) Plus](Types# [IdList](Types#IdList) Plus)  ] [  [ [AttrList](Types#AttrList) 3](Types# [AttrList](Types#AttrList) 3)  ]  [_Expr](Types#_Expr)

desc_compute.txt

```Cpp
 //test_compute.inp 
/*
test_compute.inp
Prototype:
Hash_buckets compute [ IdListPlus ] [ AttrList3 ] _Expr
*/



``` 

___
## count:

count|PROTOTYPE

Counts number of records. Print_stats is more descriptive.

```Cpp
 //test_count.inp 
/*
test_count.inp
Prototype:
count|PROTOTYPE
*/

file generate1 [](x0 int2 , x1 int1, name char[5]) _generate 1 // generate data
print count generate1
;

/* 
Output:
count=5
*/




``` 

___
## csv_file:

csv_file ID STRING_CONST [  [Opt [IdList](Types#IdList) ](Types#Opt [IdList](Types#IdList) )  ] (  [FieldList](Types#FieldList)  )

Exports a file as a csv file. Importing this file requires the use of a macro: auto_csv.inp. The resulting file generated_data.bp is the product of a process of data discovery. A note about file names. The '%n' is the rank for each process. Files are usually named using the rank_num in order to avoid over-writing files on machines in which multiple processes are running.

```Cpp
 //test_csv_file.inp 
/*
test_csv_file.inp
Prototype:
csv_file ID STRING_CONST [ OptIdList ] ( FieldList )
*/


file file1 [](x0 int2 , x1 int1) _generate 1 // generate data
print [0,5] "testdata.csv" file1 

csv_file y "testdata.csv" [] (x0 int2, v1 int1) //Import existing csv file where you know input types ahead of time
print [0,5] y


//csv import 
use "auto_csv.inp"
$auto_csv("../testdata/generated_data.%n.csv","generated_data","generated_data.bp") //Import using data discovery



;

/*
Output:
 START

x0,v1
0,0
24608,90
29780,72
16064,68
5017,52
opening file: ../testdata/generated_data.0.csv
opening file: ../testdata/generated_data.2.csv
opening file: ../testdata/generated_data.4.csv
opening file: ../testdata/generated_data.1.csv
opening file: ../testdata/generated_data.3.csv

*/
``` 

___
## dedupe:

[Hash_buckets](Types#Hash_buckets)  dedupe  [_Expr](Types#_Expr) 

 [Hash_buckets](Types#Hash_buckets)  dedupe [  [ [IdList](Types#IdList) Plus](Types# [IdList](Types#IdList) Plus)  ]  [_Expr](Types#_Expr)

desc_dedupe.txt

```Cpp
 //test_dedupe.inp 
/*
test_dedupe.inp
Prototype:
Hash_buckets dedupe _Expr
Hash_buckets dedupe [ IdListPlus ] _Expr
*/



``` 

___
## dedupe2:

[Hash_buckets](Types#Hash_buckets)  dedupe2 [  [ [IdList](Types#IdList) Plus](Types# [IdList](Types#IdList) Plus)  ]  [_Expr](Types#_Expr)

desc_dedupe2.txt

```Cpp
 //test_dedupe2.inp 
/*
test_dedupe2.inp
Prototype:
Hash_buckets dedupe2 [ IdListPlus ] _Expr
*/



``` 

___
## dedupe_max:

[Hash_buckets](Types#Hash_buckets)  dedupe_max [  [ [IdList](Types#IdList) Plus](Types# [IdList](Types#IdList) Plus)  ] [  [IdList](Types#IdList)  ]  [_Expr](Types#_Expr)

desc_dedupe_max.txt

```Cpp
 //test_dedupe_max.inp 
/*
test_dedupe_max.inp
Prototype:
Hash_buckets dedupe_max [ IdListPlus ] [ IdList ] _Expr
*/



``` 

___
## dedupe_min:

[Hash_buckets](Types#Hash_buckets)  dedupe_min [  [ [IdList](Types#IdList) Plus](Types# [IdList](Types#IdList) Plus)  ] [  [IdList](Types#IdList)  ]  [_Expr](Types#_Expr)

desc_dedupe_min.txt

```Cpp
 //test_dedupe_min.inp 
/*
test_dedupe_min.inp
Prototype:
Hash_buckets dedupe_min [ IdListPlus ] [ IdList ] _Expr
*/



``` 

___
## default:

default|PROTOTYPE

desc_default.txt

```Cpp
 //test_default.inp 
/*
test_default.inp
Prototype:
default|PROTOTYPE
*/



``` 

___
## edit_dist:

edit_dist|PROTOTYPE

desc_edit_dist.txt

```Cpp
 //test_edit_dist.inp 
/*
test_edit_dist.inp
Prototype:
edit_dist|PROTOTYPE
*/



``` 

___
## embed:

embed _FILE ID [  [Opt [IdList](Types#IdList) ](Types#Opt [IdList](Types#IdList) )  ] (  [FieldList](Types#FieldList)  )

embed _FILE  [ALIAS_ID](Types#ALIAS_ID)  AS_FILE  [ID_T](Types#ID_T) 

embed _FILE  [ALIAS_ID](Types#ALIAS_ID)  AS_FILE  [ID_T](Types#ID_T)  (  [ [AttrList](Types#AttrList) 4](Types# [AttrList](Types#AttrList) 4)  )

embed _FILE  [ALIAS_ID](Types#ALIAS_ID)  (  [ [ [AttrList](Types#AttrList) 4](Types# [AttrList](Types#AttrList) 4) List](Types# [ [AttrList](Types#AttrList) 4](Types# [AttrList](Types#AttrList) 4) List)  )

embed STRING_CONST

desc_embed.txt

```Cpp
 //test_embed.inp 
/*
test_embed.inp
Prototype:
embed _FILE ID [ OptIdList ] ( FieldList )
embed _FILE ALIAS_ID AS_FILE ID_T
embed _FILE ALIAS_ID AS_FILE ID_T ( AttrList4 )
embed _FILE ALIAS_ID ( AttrList4List )
embed STRING_CONST
*/



``` 

___
## embed_execute:

embed_execute STRING_CONST

desc_embed_execute.txt

```Cpp
 //test_embed_execute.inp 
/*
test_embed_execute.inp
Prototype:
embed_execute STRING_CONST
*/



``` 

___
## embed_execute_end:

embed_execute_end STRING_CONST

desc_embed_execute_end.txt

```Cpp
 //test_embed_execute_end.inp 
/*
test_embed_execute_end.inp
Prototype:
embed_execute_end STRING_CONST
*/



``` 

___
## end:

end|PROTOTYPE

desc_end.txt

```Cpp
 //test_end.inp 
/*
test_end.inp
Prototype:
end|PROTOTYPE
*/



``` 

___
## erase:

erase  [StringConsts](Types#StringConsts) 

erase  [IdList](Types#IdList)

desc_erase.txt

```Cpp
 //test_erase.inp 
/*
test_erase.inp
Prototype:
erase StringConsts
erase IdList
*/



``` 

___
## exclude:

exclude [  [AttrList](Types#AttrList)  ] Expr

desc_exclude.txt

```Cpp
 //test_exclude.inp 
/*
test_exclude.inp
Prototype:
exclude [ AttrList ] Expr
*/



``` 

___
## export_result:

export_result STRING_CONST Query

desc_export_result.txt

```Cpp
 //test_export_result.inp 
/*
test_export_result.inp
Prototype:
export_result STRING_CONST Query
*/

//From bob_test2: export_result "out_put_name" sort[f1,f2] project2[all_except[],f3 char[7]=` a " b `]



``` 

___
## _fail:

_fail|PROTOTYPE

desc__fail.txt

```Cpp
 //test__fail.inp 
/*
test__fail.inp
Prototype:
_fail|PROTOTYPE
*/



``` 

___
## field_colon:

field_colon|PROTOTYPE

desc_field_colon.txt

```Cpp
 //test_field_colon.inp 
/*
test_field_colon.inp
Prototype:
field_colon|PROTOTYPE
*/



``` 

___
## _file:

_file ID STRING_CONST [  [Opt [IdList](Types#IdList) ](Types#Opt [IdList](Types#IdList) )  ] (  [FieldList](Types#FieldList)  )  [InitalizeFile](Types#InitalizeFile) 

_file ID [  [Opt [IdList](Types#IdList) ](Types#Opt [IdList](Types#IdList) )  ] (  [FieldList](Types#FieldList)  )  [InitalizeFile](Types#InitalizeFile)

desc__file.txt

```Cpp
 //test__file.inp 
/*
test__file.inp
Prototype:
_file ID STRING_CONST [ OptIdList ] ( FieldList ) InitalizeFile
_file ID [ OptIdList ] ( FieldList ) InitalizeFile
*/



``` 

___
## file_attribute:

file_attribute ID [ NUMBER_CONST ]

file_attribute [  [Condition](Types#Condition)  ]

desc_file_attribute.txt

```Cpp
 //test_file_attribute.inp 
/*
test_file_attribute.inp
Prototype:
file_attribute ID [ NUMBER_CONST ]
file_attribute [ Condition ]
*/



``` 

___
## frequecy:

[Hash_buckets](Types#Hash_buckets)  frequecy  [_Expr](Types#_Expr) 

 [Hash_buckets](Types#Hash_buckets)  frequecy [  [ [IdList](Types#IdList) Plus](Types# [IdList](Types#IdList) Plus)  ]  [_Expr](Types#_Expr)

Computes the frequency of the appearance of a data field.

```Cpp
 //test_frequecy.inp 
/*
test_frequecy.inp
Prototype:
Hash_buckets frequecy _Expr
Hash_buckets frequecy [ IdListPlus ] _Expr
*/

use "generated_data.bp"
// Use only first 1000 records
result k_generated_data select [r_num < 1000] record_number[8, 0] generated_data
keep k_generated_data
print_stats k_generated_data

result a frequency project2 [MiddleInitial] select[(MiddleInitial="A" or MiddleInitial="C")] k_generated_data
//here we are chaining 3 commands together
print a

/*
Output:
File=k_generated_data;  Record Count=1,000;     Size=558,000    Average #records=200    Max_#records[0]=1,000 (500%av)  Min_#records[1]=0 (0%av)
__count,MiddleInitial
65,A
62,C
*/

``` 

___
## function:

function ID (  [IdList](Types#IdList)  ) STRING_CONST

Allows the definition of Cpp functions and their insertion into the final generated program. See project2 for more function examples.

```Cpp
 //test_function.inp 
/*
test_function.inp
Prototype:
function ID ( IdList ) STRING_CONST
*/

//If you must define  afunction later in the code, use a semicolon before the function def

function Rand(n) -{
	if (rand()%100 ==0) return 1; else return 0; 
}-

file gen_data [](x0 int2 , x1 int1, name char[5]) _generate 100 // generate data

print count gen_data

result mr1 select[x1 < 20] gen_data
print count mr1
print [0,4] mr1
//You cannot overwrite a array-like object

result mr2 select[x1 < 20 and Rand(x1)] gen_data
print count mr2
print [0,4] mr2
;

/*
Output:
 START

count=500
count=82
x0,x1,name
32447,5,mwcje
10737,7,pxbul
6656,16,eofnc
72,19,zihkz
count=3
x0,x1,name
29579,10,jlopq
31429,19,kekbx
24514,6,htrbs
*/
``` 

___
## _generate:

_generate|PROTOTYPE

Generates data of type and quantity requested.

```Cpp
 //test__generate.inp 
/*
test__generate.inp
Prototype:
_generate|PROTOTYPE
*/

file generate1 [](x0 int2 , x1 int1, name char[5]) _generate 1 // generate data
print [0,5] generate1
print "generate1.csv" generate1  //exports generated data as csv file
result r select [x0 > 1] generate1 //saves adata as arraylike object as file.dat
keep r
;

/*
Output:
 START

x0,x1,name
3219,99,lcurc
27129,112,wnkbl
3790,126,sdfxd
15654,55,azovl
16741,78,viqsg

dominic@ubntsrv:~/Olang/btest$ ls generat*
generate1.0.dat  generate1.1.dat  generate1.2.dat  generate1.3.dat  generate1.4.dat  generate1.%n.csv  generated_data.bp


this is the result when running using 5 processes. Each process generates its own dataset.
The *.dat files are the Olang serialization form. The *.bp files are the product of data type discovery. 
The *.csv file is the combination of all (n=5) generated datasets
*/



``` 

___
## gram:

gram [ NUMBER_CONST ,  [IdList](Types#IdList)  ] [  [IdList](Types#IdList)  ]

desc_gram.txt

```Cpp
 //test_gram.inp 
/*
test_gram.inp
Prototype:
gram [ NUMBER_CONST , IdList ] [ IdList ]
*/



``` 

___
## group_sequence:

[Hash_buckets](Types#Hash_buckets)  group_sequence [  [ [AttrList](Types#AttrList) 2](Types# [AttrList](Types#AttrList) 2)  ] ID [  [ [IdList](Types#IdList) Plus](Types# [IdList](Types#IdList) Plus)  ]  [_Expr](Types#_Expr) 

 [Hash_buckets](Types#Hash_buckets)  group_sequence [  [ [AttrList](Types#AttrList) 2](Types# [AttrList](Types#AttrList) 2)  ] ID [  [ [IdList](Types#IdList) Plus](Types# [IdList](Types#IdList) Plus)  ] [  [ [ [IdList](Types#IdList) S](Types# [IdList](Types#IdList) S) Ex](Types# [ [IdList](Types#IdList) S](Types# [IdList](Types#IdList) S) Ex)  ]  [_Expr](Types#_Expr)

desc_group_sequence.txt

```Cpp
 //test_group_sequence.inp 
/*
test_group_sequence.inp
Prototype:
Hash_buckets group_sequence [ AttrList2 ] ID [ IdListPlus ] _Expr
Hash_buckets group_sequence [ AttrList2 ] ID [ IdListPlus ] [ IdListSEx ] _Expr
*/



``` 

___
## hash:

hash|PROTOTYPE

desc_hash.txt

```Cpp
 //test_hash.inp 
/*
test_hash.inp
Prototype:
hash|PROTOTYPE
*/



``` 

___
## hash_buckets:

hash_buckets|PROTOTYPE

desc_hash_buckets.txt

```Cpp
 //test_hash_buckets.inp 
/*
test_hash_buckets.inp
Prototype:
hash_buckets|PROTOTYPE
*/



``` 

___
## hash_distribute:

hash_distribute [  [IdList](Types#IdList)  ]  [NodeRanges](Types#NodeRanges)   [_Expr](Types#_Expr) 

hash_distribute [ ]  [NodeRanges](Types#NodeRanges)   [_Expr](Types#_Expr)

desc_hash_distribute.txt

```Cpp
 //test_hash_distribute.inp 
/*
test_hash_distribute.inp
Prototype:
hash_distribute [ IdList ] NodeRanges _Expr
hash_distribute [ ] NodeRanges _Expr
*/



``` 

___
## ignore:

ignore [  [IdList](Types#IdList)  ] Expr

desc_ignore.txt

```Cpp
 //test_ignore.inp 
/*
test_ignore.inp
Prototype:
ignore [ IdList ] Expr
*/



``` 

___
## in:

in|PROTOTYPE

desc_in.txt

```Cpp
 //test_in.inp 
/*
test_in.inp
Prototype:
in|PROTOTYPE
*/



``` 

___
## index:

index ID [  [IdList](Types#IdList)  ]  [_Expr](Types#_Expr)

desc_index.txt

```Cpp
 //test_index.inp 
/*
test_index.inp
Prototype:
index ID [ IdList ] _Expr
*/



``` 

___
## initialize:

initialize|PROTOTYPE

desc_initialize.txt

```Cpp
 //test_initialize.inp 
/*
test_initialize.inp
Prototype:
initialize|PROTOTYPE
*/



``` 

___
## initialize_all:

initialize_all|PROTOTYPE

desc_initialize_all.txt

```Cpp
 //test_initialize_all.inp 
/*
test_initialize_all.inp
Prototype:
initialize_all|PROTOTYPE
*/



``` 

___
## intersect:

intersect|PROTOTYPE

desc_intersect.txt

```Cpp
 //test_intersect.inp 
/*
test_intersect.inp
Prototype:
intersect|PROTOTYPE
*/



``` 

___
## join:

join|PROTOTYPE

Join two lists based on common attribute value.

```Cpp
 //test_join.inp 
/*
test_join.inp
Prototype:
join|PROTOTYPE
*/

use "generated_data.bp"

// Use only first 1000 records
result k_generated_data select [r_num < 1000] record_number[8, 0] generated_data
keep k_generated_data
print_stats k_generated_data

result out_LNMI project2 [Surname, MiddleInitial] k_generated_data
print [0,2] out_LNMI

result joinresults select[edit_dist(Surname, _Surname) = 2] (out_LNMI join[MiddleInitial] out_LNMI)
//Note the appearance of the '_Surname', which is field that is generated by the join process

print [0,10] joinresults
;


/*
Output:
File=k_generated_data;  Record Count=1,000;     Size=558,000    Average #records=200    Max_#records[0]=1,000 (500%av)  Min_#records[1]=0 (0%av)
Surname,MiddleInitial
Snodgrass,J
Harper,S
Surname,MiddleInitial,_Surname
Lay,A,Gary
Lay,A,Paz
Miller,A,Miles
Hanes,A,Hansen
Hanes,A,Jones
Hanes,A,Handy
Hanes,A,Mapes
Gary,A,Lay
Hansen,A,Hanes
Seamon,A,Simon
*/
``` 

___
## keep:

keep  [ [IdList](Types#IdList) A](Types# [IdList](Types#IdList) A)

Keeps transient results from a query.

```Cpp
 //test_keep.inp 
/*
test_keep.inp
Prototype:
keep IdListA
*/


file random_txt_array [] (field_a char [10]) _generate 10

split  testkeep1  [field_a>"m"] split f2  [field_a>"g"] f3 sort [field_a] random_txt_array
split  testkeep2  [field_a>"m"] split f4  [field_a>"g"] f5 sort [field_a] random_txt_array

print_stats random_txt_array
print_stats testkeep1
keep testkeep2
print_stats testkeep2
;

/*
Output:
File=random_txt_array;  Record Count=50;        Size=500        Average #records=10     Max_#records[0]=10 (100%av)     Min_#records[0]=10 (100%av)
File=testkeep1; Record Count=32;        Size=320        Average #records=6      Max_#records[2]=10 (156%av)     Min_#records[0]=0 (0%av)
File=testkeep2; Record Count=32;        Size=320        Average #records=6      Max_#records[2]=10 (156%av)     Min_#records[0]=0 (0%av)

ls testkeep*
testkeep2.0.dat  testkeep2.1.dat  testkeep2.2.dat  testkeep2.3.dat  testkeep2.4.dat  testkeep2.bp

*/
``` 

___
## local_compute:

local_compute [  [ [IdList](Types#IdList) Plus](Types# [IdList](Types#IdList) Plus)  ] [  [ [AttrList](Types#AttrList) 3](Types# [AttrList](Types#AttrList) 3)  ]  [_Expr](Types#_Expr)

desc_local_compute.txt

```Cpp
 //test_local_compute.inp 
/*
test_local_compute.inp
Prototype:
local_compute [ IdListPlus ] [ AttrList3 ] _Expr
*/



``` 

___
## local_dedupe:

local_dedupe [  [ [IdList](Types#IdList) Plus](Types# [IdList](Types#IdList) Plus)  ]  [_Expr](Types#_Expr) 

local_dedupe  [_Expr](Types#_Expr)

desc_local_dedupe.txt

```Cpp
 //test_local_dedupe.inp 
/*
test_local_dedupe.inp
Prototype:
local_dedupe [ IdListPlus ] _Expr
local_dedupe _Expr
*/



``` 

___
## local_group_sequence:

[Hash_buckets](Types#Hash_buckets)  local_group_sequence [  [ [AttrList](Types#AttrList) 2](Types# [AttrList](Types#AttrList) 2)  ] ID [  [ [IdList](Types#IdList) Plus](Types# [IdList](Types#IdList) Plus)  ]  [_Expr](Types#_Expr) 

 [Hash_buckets](Types#Hash_buckets)  local_group_sequence [  [ [AttrList](Types#AttrList) 2](Types# [AttrList](Types#AttrList) 2)  ] ID [  [ [IdList](Types#IdList) Plus](Types# [IdList](Types#IdList) Plus)  ] [  [ [ [IdList](Types#IdList) S](Types# [IdList](Types#IdList) S) Ex](Types# [ [IdList](Types#IdList) S](Types# [IdList](Types#IdList) S) Ex)  ]  [_Expr](Types#_Expr)

desc_local_group_sequence.txt

```Cpp
 //test_local_group_sequence.inp 
/*
test_local_group_sequence.inp
Prototype:
Hash_buckets local_group_sequence [ AttrList2 ] ID [ IdListPlus ] _Expr
Hash_buckets local_group_sequence [ AttrList2 ] ID [ IdListPlus ] [ IdListSEx ] _Expr
*/



``` 

___
## local_index:

local_index ID [  [IdList](Types#IdList)  ]  [_Expr](Types#_Expr)

desc_local_index.txt

```Cpp
 //test_local_index.inp 
/*
test_local_index.inp
Prototype:
local_index ID [ IdList ] _Expr
*/



``` 

___
## local_join:

local_join|PROTOTYPE

desc_local_join.txt

```Cpp
 //test_local_join.inp 
/*
test_local_join.inp
Prototype:
local_join|PROTOTYPE
*/



``` 

___
## local_join_no_sort:

local_join_no_sort|PROTOTYPE

desc_local_join_no_sort.txt

```Cpp
 //test_local_join_no_sort.inp 
/*
test_local_join_no_sort.inp
Prototype:
local_join_no_sort|PROTOTYPE
*/



``` 

___
## local_lookup:

local_lookup ID [  [IdList](Types#IdList)  ]  [_Expr](Types#_Expr)

desc_local_lookup.txt

```Cpp
 //test_local_lookup.inp 
/*
test_local_lookup.inp
Prototype:
local_lookup ID [ IdList ] _Expr
*/



``` 

___
## local_print:

local_print STRING_CONST Query

local_print Query

local_print COUNT Query

local_print [  [SNC](Types#SNC)  , NUMBER_CONST ] Query

local_print [  [SNC](Types#SNC)  , NUMBER_CONST ] STRING_CONST Query

Prints from each node.

```Cpp
 //test_local_print.inp 
/*
test_local_print.inp
Prototype:
local_print STRING_CONST Query
local_print Query
local_print COUNT Query
local_print [ SNC , NUMBER_CONST ] Query
local_print [ SNC , NUMBER_CONST ] STRING_CONST Query
*/

file generate1 [](x0 int2 , x1 int1, name char[5]) _generate 1 // generate data
print count generate1
//local_print "hello"  //does not work!!
local_print count generate1
local_print generate1
;

/*
Output:
count=5
node=0 count=1
node=1 count=1
node=2 count=1
node=3 count=1
node=4 count=1
node#,x0,x1,name
0,27407,77,lfnye
1,27584,30,bmkdb
2,23816,8,yvctn
3,3948,114,nhyjy
4,577,21,ornbk
*/



``` 

___
## local_sort:

local_sort [  [ [IdList](Types#IdList) S](Types# [IdList](Types#IdList) S)  ]  [_Expr](Types#_Expr)

Performs a local sort. 

```Cpp
 //test_local_sort.inp 
/*
test_local_sort.inp
Prototype:
local_sort [ IdListS ] _Expr
*/

file generate1 [](x0 int1, name char[2]) _generate 2 // generate data
print count generate1

print "local sort"
result x local_sort [name] generate1
local_print x

print "global sort"
result y sort [name] generate1
print y
;


/*
Output:
count=10
local sort
node#,x0,name
0,66,by
0,30,te
1,123,gh
1,105,hk
2,27,tt
2,64,zn
3,16,fp
3,64,io
4,29,du
4,46,rv
global sort
x0,name
66,by
29,du
16,fp
123,gh
105,hk
64,io
46,rv
30,te
27,tt
64,zn
*/


``` 

___
## lookup:

lookup ID [  [IdList](Types#IdList)  ]  [_Expr](Types#_Expr)

desc_lookup.txt

```Cpp
 //test_lookup.inp 
/*
test_lookup.inp
Prototype:
lookup ID [ IdList ] _Expr
*/



``` 

___
## macro:

macro|PROTOTYPE

desc_macro.txt

```Cpp
 //test_macro.inp 
/*
test_macro.inp
Prototype:
macro|PROTOTYPE
*/



``` 

___
## macro2:

macro2|PROTOTYPE

desc_macro2.txt

```Cpp
 //test_macro2.inp 
/*
test_macro2.inp
Prototype:
macro2|PROTOTYPE
*/



``` 

___
## macro_m4:

macro_m4|PROTOTYPE

desc_macro_m4.txt

```Cpp
 //test_macro_m4.inp 
/*
test_macro_m4.inp
Prototype:
macro_m4|PROTOTYPE
*/



``` 

___
## max_combinations:

max_combinations|PROTOTYPE

desc_max_combinations.txt

```Cpp
 //test_max_combinations.inp 
/*
test_max_combinations.inp
Prototype:
max_combinations|PROTOTYPE
*/



``` 

___
## minimum_closure:

minimum_closure  [_Expr](Types#_Expr) 

minimum_closure [ NUMBER_CONST ]  [_Expr](Types#_Expr)

desc_minimum_closure.txt

```Cpp
 //test_minimum_closure.inp 
/*
test_minimum_closure.inp
Prototype:
minimum_closure _Expr
minimum_closure [ NUMBER_CONST ] _Expr
*/



``` 

___
## minus:

minus|PROTOTYPE

desc_minus.txt

```Cpp
 //test_minus.inp 
/*
test_minus.inp
Prototype:
minus|PROTOTYPE
*/



``` 

___
## multi_group_sequence:

[Hash_buckets](Types#Hash_buckets)  multi_group_sequence [  [FieldList](Types#FieldList)  ] ID [  [IdList](Types#IdList)  ] [ ExprList2 ]

desc_multi_group_sequence.txt

```Cpp
 //test_multi_group_sequence.inp 
/*
test_multi_group_sequence.inp
Prototype:
Hash_buckets multi_group_sequence [ FieldList ] ID [ IdList ] [ ExprList2 ]
*/



``` 

___
## new_tag:

new_tag  [JSon](Types#JSon)  Expr

desc_new_tag.txt

```Cpp
 //test_new_tag.inp 
/*
test_new_tag.inp
Prototype:
new_tag JSon Expr
*/



``` 

___
## _option:

_option (  [StringConsts](Types#StringConsts)  )

desc__option.txt

```Cpp
 //test__option.inp 
/*
test__option.inp
Prototype:
_option ( StringConsts )
*/



``` 

___
## parallel:

parallel PROJECT [  [ [AttrList](Types#AttrList) 2](Types# [AttrList](Types#AttrList) 2)  ] Expr

parallel ID ID PROJECT [  [ [AttrList](Types#AttrList) 2](Types# [AttrList](Types#AttrList) 2)  ] Expr

desc_parallel.txt

```Cpp
 //test_parallel.inp 
/*
test_parallel.inp
Prototype:
parallel PROJECT [ AttrList2 ] Expr
parallel ID ID PROJECT [ AttrList2 ] Expr
*/



``` 

___
## parallel_group_sequence:

[Hash_buckets](Types#Hash_buckets)  parallel_group_sequence [  [ [AttrList](Types#AttrList) 2](Types# [AttrList](Types#AttrList) 2)  ] ID [  [ [IdList](Types#IdList) Plus](Types# [IdList](Types#IdList) Plus)  ]  [_Expr](Types#_Expr) 

 [Hash_buckets](Types#Hash_buckets)  parallel_group_sequence [  [ [AttrList](Types#AttrList) 2](Types# [AttrList](Types#AttrList) 2)  ] ID [  [ [IdList](Types#IdList) Plus](Types# [IdList](Types#IdList) Plus)  ] [  [ [ [IdList](Types#IdList) S](Types# [IdList](Types#IdList) S) Ex](Types# [ [IdList](Types#IdList) S](Types# [IdList](Types#IdList) S) Ex)  ]  [_Expr](Types#_Expr)

desc_parallel_group_sequence.txt

```Cpp
 //test_parallel_group_sequence.inp 
/*
test_parallel_group_sequence.inp
Prototype:
Hash_buckets parallel_group_sequence [ AttrList2 ] ID [ IdListPlus ] _Expr
Hash_buckets parallel_group_sequence [ AttrList2 ] ID [ IdListPlus ] [ IdListSEx ] _Expr
*/



``` 

___
## param_add:

param_add ID STRING_CONST

desc_param_add.txt

```Cpp
 //test_param_add.inp 
/*
test_param_add.inp
Prototype:
param_add ID STRING_CONST
*/



``` 

___
## print:

print Query

print COUNT Query

print STRING_CONST Query

print STRING_CONST

print [  [SNC](Types#SNC)  , NUMBER_CONST ] Query

print [  [SNC](Types#SNC)  , NUMBER_CONST ] STRING_CONST Query

print TIME

Prints to sdt_out.

```Cpp
 //test_print.inp 
/*
test_print.inp
Prototype:
print Query
print COUNT Query
print STRING_CONST Query
print STRING_CONST
print [  [SNC](Types#SNC)  , NUMBER_CONST ] Query
print [  [SNC](Types#SNC)  , NUMBER_CONST ] STRING_CONST Query
print TIME
*/
file f1	    [](x0 int1 , x1 int1) _generate 20 // generate data

print [0,5] select [(x0 > x1)] f1 //print Query

print count f1//print COUNT Query

print "test.csv" f1 //print STRING_CONST Query writes to file.

print [-10, 10] sort [x0, -x1] f1 //print [ SNC , NUMBER_CONST ] Query

print "yo" //print STRING_CONST

//DONT_KNOW //print [ SNC , NUMBER_CONST ] STRING_CONST Query 

print time //print TIME
;

``` 

___
## print_nl:

print_nl STRING_CONST

Prints constant string to std_out without endl.

```Cpp
 //test_print_nl.inp 
/*
test_print_nl.inp
Prototype:
print_nl STRING_CONST
*/

file f1	    [](x0 int1 , x1 int1) _generate 20 // generate data

print_nl "y"
print_nl "y"
print_nl "y"
print_nl "y"
print_stats f1

;


/*
Output: 
yyyyFile=f1;    Record Count=100;       Size=200        Average #records=20     Max_#records[0]=20 (100%av)     Min_#records[0]=20 (100%av)
       Min_#records[0]=20 (100%av)
*/
``` 

___
## print_stats:

print_stats  [ID_T](Types#ID_T)

Prints stats describing an imported dataset.

```Cpp
 //test_print_stats.inp 
/*
test_print_stats.inp
Prototype:
print_stats ID_T
*/

file f1	    [](x0 int1 , x1 int1, x2 int2, x4 int4) _generate 20 // generate data

print_stats f1

result p_result project [x1] f1

print_stats p_result
;


/*
File=f1;        Record Count=100;       Size=800        Average #records=20     Max_#records[0]=20 (100%av)       Min_#records[0]=20 (100%av)
File=p_result;  Record Count=100;       Size=100        Average #records=20     Max_#records[0]=20 (100%av)       Min_#records[0]=20 (100%av)
*/
``` 

___
## project:

project [  [AttrList](Types#AttrList)  ] Expr

Extracts columns of data from array-like object.

```Cpp
 //test_project.inp 
/*
test_project.inp
Prototype:
project [ AttrList ] Expr
*/

use "generated_data.bp"
// Use only first 1000 records
result k_generated_data select [r_num < 1000] record_number[8, 0] generated_data


result a sort [MiddleInitial] project [MiddleInitial] k_generated_data

print [0, 10] a
;

/*
Output:
MiddleInitial
A
A
A
A
A
A
A
A
A
A
*/

``` 

___
## project2:

project2 [  [ [AttrList](Types#AttrList) 2](Types# [AttrList](Types#AttrList) 2)  ] Expr

Extends features of project by allowing calculations to be performed in-flight.

```Cpp
 //test_project2.inp 
/*
test_project2.inp
Prototype:
project2 [ AttrList ] Expr
*/

use "generated_data.bp"
// Use only first 1000 records
result k_generated_data select [r_num < 1000] record_number[8, 0] generated_data

print "1. project2: Longitude"
result out_project2 project2 [Lo = Longitude] k_generated_data
print [0,2] out_project2
keep out_project2

print "2. project2: : all_except"
result out_project3 project2 [all_except[Latitude,Longitude]] k_generated_data
print_stats out_project3


print "3. project2: convert results export as new attribute"
result out_project4 project2 [F float = Latitude*Longitude] k_generated_data
print [0,2] out_project4

print "4. project2: combo"
result out_project5 project2 [Lo = Longitude, F float = Latitude*Longitude] k_generated_data
print_stats out_project5


print "5. function call"
//The only reason the semicolon is here to avoid an error I get that seems to be due to artifact of inserting functions deep into a script
;
a, b function func1 (c,d)-{
	a = d * c;
	b = d + c;
}-

result out_project6 project2 [(F1 float, F2 float)=func1(Latitude, Longitude)] generated_data
print_stats out_project6

print "6. function call with static variable"

;
a, b, b2 function func2 (c, d)-{
	static int x = 0;
	b2 = rank + cluster_size*(x++);
	a = d * c;
	b = d + c;

}-

result out_project7 project2 [(F1 float,F2 float, I int8)=func2(Latitude, Longitude)] k_generated_data
print [0,2] out_project7

print "7. function call with no params"
;
y function func3 ()-{
	static int x = 0;
	y = x++;
}-
result out_project8 project2 [(I int8)=func3()] k_generated_data
print [0,4] out_project8

print "8. function_call4  No params sent in random out"
;
y function func4 ()-{
	static int x = 0;
	y = rand()%100*x++;
}-
result out_project9 project2 [(I int8)=func4()] k_generated_data
print [0,4] out_project9

print "9. function_call5  Custom search string : Find Pontiac"
use "string_op.inp"
y, p function func5 (s)-{
	char str[sizeof(s)+1];
	strncpy(str, s , sizeof(s));
	str[sizeof(s)] = '\0';
	static int x = 0;
	y = x++;
	const char* q = strstr((const char*)str, (char*)"Pontiac");
	//printf(">%s< find: %s\n", str, q);
	if (q != NULL) p = 1; else p = 0;
}-
result out_project10 project2 [Vehicle, (I int8, P int8)=func5(Vehicle)] k_generated_data

print [0,4] select [(P=1)] out_project10
;

/*
Output:
1. project2: Longitude
Lo
-82.5788
-71.3877
2. project2: : all_except
File=out_project3;      Record Count=1,000;     Size=542,000    Average #records=200    Max_#records[0]=1,000 (500%av)  Min_#records[1]=0 (0%av)
3. project2: convert results export as new attribute
F
-2270.97
-3022.08
4. project2: combo
File=out_project5;      Record Count=1,000;     Size=16,000     Average #records=200    Max_#records[0]=1,000 (500%av)  Min_#records[1]=0 (0%av)
5. function call
File=out_project6;      Record Count=50,000;    Size=800,000    Average #records=10,000 Max_#records[0]=50,000 (500%av) Min_#records[1]=0 (0%av)
6. function call with static variable
F1,F2,I
-2270.97,-55.0781,0
-3022.08,-29.0543,5
7. function call with no params
I
0
1
2
3
8. function_call4  No params sent in random out
I
0
83
110
108
9. function_call5  Custom search string
Find Pontiac
Vehicle,I,P
1998 Pontiac Firebird,5,1
2002 Pontiac Grand Prix,27,1
1998 Pontiac Grand Prix,135,1
1996 Pontiac Trans Sport,151,1
*/
``` 

___
## record_number:

record_number [ NUMBER_CONST ] Expr

record_number [ NUMBER_CONST , NUMBER_CONST ] Expr

"Appends a rec_num field to your dataset. First input number specifies the int type (1,2,4,8) second is the starting number (default = 0). Watch for buffer overruns!"

```Cpp
 //test_record_number.inp 
/*
test_record_number.inp
Prototype:
record_number [ NUMBER_CONST ] Expr
record_number [ NUMBER_CONST , NUMBER_CONST ] Expr
*/

file test[](a int4, b int4, c int4)_generate 10000000
print [-1, 1] record_number[1, 0] test
print [-1, 1] record_number[2, 0] test
print [-1, 1] record_number[4, 0] test
print [-1, 1] record_number[8, 0] test
;
/*
Output:

r_num,a,b,c
127,1435288117,1009936829,7109868
r_num,a,b,c
-3969,1435288117,1009936829,7109868
r_num,a,b,c
49999999,1435288117,1009936829,7109868
r_num,a,b,c
49999999,1435288117,1009936829,7109868
*/




``` 

___
## rename:

rename [  [RenameList](Types#RenameList)  ] Expr

Rename fields.

```Cpp
 //test_rename.inp 
/*
test_rename.inp
Prototype:
rename [ RenameList ] Expr
*/
/*
test_keep.inp
Prototype:
keep IdListA
*/


//generate random data
file rename_test[](a int4, b int4, c int4)_generate 1


print [1, 10] rename [A=a,B/b] rename_test
print [1, 10] rename [all_except[c]"__%n__"] rename_test


print [1, 10] record_number[4, 100] rename_test
;
/*
Output:
A,B,c
1041389767,1569165983,12440133
1181556907,228577887,1550935245
1190328567,1437965939,1793242263
616220567,918638646,2136440101
510015301,1524829000,1364071134
__a__,__b__,c
1041389767,1569165983,12440133
1181556907,228577887,1550935245
1190328567,1437965939,1793242263
616220567,918638646,2136440101
510015301,1524829000,1364071134
r_num,a,b,c
100,1041389767,1569165983,12440133
101,1181556907,228577887,1550935245
102,1190328567,1437965939,1793242263
103,616220567,918638646,2136440101
104,510015301,1524829000,1364071134
*/


``` 

___
## required:

required|PROTOTYPE

desc_required.txt

```Cpp
 //test_required.inp 
/*
test_required.inp
Prototype:
required|PROTOTYPE
*/



``` 

___
## result:

result  [ALIAS_ID](Types#ALIAS_ID)  STRING_CONST STRING_CONST Query

result  [ALIAS_ID](Types#ALIAS_ID)  Query

Maps the result of a Query to a new array-like object.

```Cpp
 //test_result.inp 
/*
test_result.inp
Prototype:
result ALIAS_ID STRING_CONST STRING_CONST Query
result ALIAS_ID Query
*/

file f1	    [](field0 int1 , field1 int1) _generate 20 // generate data

result p_result project [field1] f1

print_stats p_result
;


/*
File=p_result;  Record Count=100;       Size=100        Average #records=20     Max_#records[0]=20 (100%av)     Min_#records[0]=20 (100%av)
*/
``` 

___
## safe:

safe  [ [IdList](Types#IdList) A](Types# [IdList](Types#IdList) A)

desc_safe.txt

```Cpp
 //test_safe.inp 
/*
test_safe.inp
Prototype:
safe IdListA
*/



``` 

___
## sdiff:

sdiff|PROTOTYPE

desc_sdiff.txt

```Cpp
 //test_sdiff.inp 
/*
test_sdiff.inp
Prototype:
sdiff|PROTOTYPE
*/



``` 

___
## select:

select [  [Condition](Types#Condition)  ] Expr

"Select on condition, or combinations of conditions."

```Cpp
 //test_select.inp 
/*
test_select.inp
Prototype:
select [ Condition ] Expr
*/

use "generated_data.bp"

// Use only first 1000 records
result k_generated_data select [r_num < 1000] record_number[8, 0] generated_data
keep k_generated_data
print_stats k_generated_data


result out_LNMI project2 [Surname, MiddleInitial] k_generated_data
print [0,2] out_LNMI

result CA_MI select[(MiddleInitial="A" or MiddleInitial="C")] out_LNMI
print count  out_LNMI
print count CA_MI

result mr select[edit_dist(Surname, _Surname) = 2] (select[(MiddleInitial="A" or MiddleInitial="C")] 
print [0,4] mr
;

/*
Output:
File=k_generated_data;  Record Count=1,000;     Size=558,000    Average #records=200    Max_#records[0]=1,000 (500%av)  Min_#records[1]=0 (0%av)
Surname,MiddleInitial
Snodgrass,J
Harper,S
count=1,000
count=127
Surname,MiddleInitial,_Surname
Lay,A,Gary
Lay,A,Paz
Miller,A,Miles
Hanes,A,Hansen
*/


``` 

___
## sequence:

sequence [  [ [AttrList](Types#AttrList) 2](Types# [AttrList](Types#AttrList) 2)  ] ID Expr

desc_sequence.txt

```Cpp
 //test_sequence.inp 
/*
test_sequence.inp
Prototype:
sequence [ AttrList2 ] ID Expr
*/



``` 

___
## single:

single|PROTOTYPE

desc_single.txt

```Cpp
 //test_single.inp 
/*
test_single.inp
Prototype:
single|PROTOTYPE
*/



``` 

___
## single_result:

single_result  [ALIAS_ID](Types#ALIAS_ID)  STRING_CONST Query

single_result  [ALIAS_ID](Types#ALIAS_ID)  STRING_CONST STRING_CONST Query

single_result  [ALIAS_ID](Types#ALIAS_ID)  Query

desc_single_result.txt

```Cpp
 //test_single_result.inp 
/*
test_single_result.inp
Prototype:
single_result ALIAS_ID STRING_CONST Query
single_result ALIAS_ID STRING_CONST STRING_CONST Query
single_result ALIAS_ID Query
*/



``` 

___
## single_result_to_all:

single_result_to_all  [ALIAS_ID](Types#ALIAS_ID)  STRING_CONST Query

single_result_to_all  [ALIAS_ID](Types#ALIAS_ID)  STRING_CONST STRING_CONST Query

single_result_to_all  [ALIAS_ID](Types#ALIAS_ID)  Query

desc_single_result_to_all.txt

```Cpp
 //test_single_result_to_all.inp 
/*
test_single_result_to_all.inp
Prototype:
single_result_to_all ALIAS_ID STRING_CONST Query
single_result_to_all ALIAS_ID STRING_CONST STRING_CONST Query
single_result_to_all ALIAS_ID Query
*/



``` 

___
## sort:

sort [  [ [IdList](Types#IdList) S](Types# [IdList](Types#IdList) S)  ]  [_Expr](Types#_Expr)

Performs a sort on the data.

```Cpp
 //test_sort.inp 
/*
test_sort.inp
Prototype:
sort [ IdListS ] _Expr
*/


file generate1 [](name char[1], x0 int1) _generate 2 // generate data

print "global sort"
result y sort [name, x0] generate1
print y
;


/*
global sort
name,x0
c,115
i,26
i,56
i,62
j,29
p,96
r,7
u,87
v,97
x,85
*/



``` 

___
## split:

split  [ALIAS_ID](Types#ALIAS_ID)   [Opt [StringConsts](Types#StringConsts) ](Types#Opt [StringConsts](Types#StringConsts) )  [  [Condition](Types#Condition)  ]  [ALIAS_ID](Types#ALIAS_ID)   [Opt [StringConsts](Types#StringConsts) ](Types#Opt [StringConsts](Types#StringConsts) )  Query

split  [ALIAS_ID](Types#ALIAS_ID)   [Opt [StringConsts](Types#StringConsts) ](Types#Opt [StringConsts](Types#StringConsts) )  Query

"Splits data based on conditional. Proceeds from right to left using each conditional as a filter. 'split f2  [field_a>""g""] f3' is read: Place in f2, those records from f3 that have field_a > ""g"". The results (f1, f2, f3) are not array-like objects like random_txt_array is. Only after they are 'kept', are they accessible as ID_T types."

```Cpp
 //test_split.inp 
/*
test_split.inp
Prototype:
split ALIAS_ID OptStringConsts [ Condition ] ALIAS_ID OptStringConsts Query
split ALIAS_ID OptStringConsts Query
*/

file random_txt_array [] (field_a char [10]) _generate 10
print_stats random_txt_array


split  f1  [field_a>"m"] split f2  [field_a>"g"] f3 sort [field_a] random_txt_array

print_stats random_txt_array

keep f1
print_stats f1

result u( f1 union ( f2 union f3 ))


print count u
print count f1
print "\n\nf1"
print [0,1] f1
print [-1,1] f1
print "\n\nf2"
print count f2
print [0,1] f2
print [-1,1] f2
print "\n\nf3"
print count f3
print [0,1] f3
print [-1,1] f3

validate u=random_txt_array

;

/*
Output:
START

File=random_txt_array;  Record Count=50;        Size=500        Average #records=10     Max_#records[0]=10 (100%av)     Min_#records[0]=10 (100%av)
File=random_txt_array;  Record Count=50;        Size=500        Average #records=10     Max_#records[0]=10 (100%av)     Min_#records[0]=10 (100%av)
File=f1;        Record Count=24;        Size=240        Average #records=4      Max_#records[3]=10 (208%av)     Min_#records[0]=0 (0%av)
count=50
count=24


f1
field_a
mbwllnbvso
field_a
znotpqumcp


f2
count=11
field_a
iaugwccyue
field_a
lvwtmlctfa


f3
count=15
field_a
apkxgvjpan
field_a
fonomsyayo
*/
``` 

___
## template:

template|PROTOTYPE

desc_template.txt

```Cpp
 //test_template.inp 
/*
test_template.inp
Prototype:
template|PROTOTYPE
*/



``` 

___
## time:

time|PROTOTYPE

Returns time.

```Cpp
 //test_time.inp 
/*
test_time.inp
Prototype:
time|PROTOTYPE
*/


print time

/*
Output:
Mon Mar 16 16:37:47 2015
*/
``` 

___
## _trace:

_trace [  [Condition](Types#Condition)  ]

desc__trace.txt

```Cpp
 //test__trace.inp 
/*
test__trace.inp
Prototype:
_trace [ Condition ]
*/



``` 

___
## tselect:

tselect|PROTOTYPE

desc_tselect.txt

```Cpp
 //test_tselect.inp 
/*
test_tselect.inp
Prototype:
tselect|PROTOTYPE
*/



``` 

___
## type_check:

type_check [  [TypeDef](Types#TypeDef)  , ID ]  [ID_T](Types#ID_T)

desc_type_check.txt

```Cpp
 //test_type_check.inp 
/*
test_type_check.inp
Prototype:
type_check [ TypeDef , ID ] ID_T
*/



``` 

___
## union:

union|PROTOTYPE

Combines two array-like objects with compatible field_names.

```Cpp
 //test_union.inp 
/*
test_union.inp
Prototype:
union|PROTOTYPE
*/

file random_txt_array [] (field_a char [10]) _generate 10000
print_stats random_txt_array


split  f1  [field_a>"m"] split f2  [field_a>"g"] f3 sort [field_a] random_txt_array

result u( f1 union ( f2 union f3 ))


print count u
print count f1
print "\n\nf1"
print [0,1] f1
print [-1,1] f1
print "\n\nf2"
print count f2
print [0,1] f2
print [-1,1] f2
print "\n\nf3"
print count f3
print [0,1] f3
print [-1,1] f3

validate u=random_txt_array

;

/*
Output:
START

File=random_txt_array;  Record Count=50,000;    Size=500,000    Average #records=10,000   Max_#records[0]=10,000 (100%av) Min_#records[0]=10,000 (100%av)
count=50,000
count=26,989


f1
field_a
maacwodskn
field_a
zzzosnixnu


f2
count=11,428
field_a
gaakvedkrl
field_a
lzzsechgwt


f3
count=11,583
field_a
aaacuadkue
field_a
fzzxwdxkgn
*/
``` 

___
## union2:

union2|PROTOTYPE

desc_union2.txt

```Cpp
 //test_union2.inp 
/*
test_union2.inp
Prototype:
union2|PROTOTYPE
*/



``` 

___
## union_add:

union_add ID Query

desc_union_add.txt

```Cpp
 //test_union_add.inp 
/*
test_union_add.inp
Prototype:
union_add ID Query
*/



``` 

___
## union_add2:

union_add2 ID Query

desc_union_add2.txt

```Cpp
 //test_union_add2.inp 
/*
test_union_add2.inp
Prototype:
union_add2 ID Query
*/



``` 

___
## union_end:

union_end ID

desc_union_end.txt

```Cpp
 //test_union_end.inp 
/*
test_union_end.inp
Prototype:
union_end ID
*/



``` 

___
## use:

use  [StringConsts](Types#StringConsts)

desc_use.txt

```Cpp
 //test_use.inp 
/*
test_use.inp
Prototype:
use StringConsts
*/



``` 

___
## validate:

validate Query = Query

validate NUMBER_CONST = COUNT Query

validate COUNT Query = COUNT Query

desc_validate.txt

```Cpp
 //test_validate.inp 
/*
test_validate.inp
Prototype:
validate Query = Query
validate NUMBER_CONST = COUNT Query
validate COUNT Query = COUNT Query
*/



``` 

___
## virtual_project:

virtual_project [  [ [AttrList](Types#AttrList) X](Types# [AttrList](Types#AttrList) X)  ] Expr

desc_virtual_project.txt

```Cpp
 //test_virtual_project.inp 
/*
test_virtual_project.inp
Prototype:
virtual_project [ AttrListX ] Expr
*/



``` 

___
## while:

while ID program END

desc_while.txt

```Cpp
 //test_while.inp 
/*
test_while.inp
Prototype:
while ID program END
*/



``` 

___
## while_change:

while_change ID program END

desc_while_change.txt

```Cpp
 //test_while_change.inp 
/*
test_while_change.inp
Prototype:
while_change ID program END
*/



``` 

___
## words:

words [ NUMBER_CONST ,  [IdList](Types#IdList)  ] [  [IdList](Types#IdList)  ] Expr

desc_words.txt

```Cpp
 //test_words.inp 
/*
test_words.inp
Prototype:
words [ NUMBER_CONST , IdList ] [ IdList ] Expr
*/



``` 

___
