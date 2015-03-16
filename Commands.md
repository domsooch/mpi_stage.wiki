

# Commands:

[add_tag](Commands#add_tag), [after](Commands#after), [alias](Commands#alias), [all_except](Commands#all_except), [append_tag](Commands#append_tag), [as_file](Commands#as_file), [balance](Commands#balance), [bigendian_project](Commands#bigendian_project), [blob](Commands#blob), [closure](Commands#closure), [cluster_sort](Commands#cluster_sort), [compute](Commands#compute), [count](Commands#count), [csv_file](Commands#csv_file), [dedupe](Commands#dedupe), [dedupe2](Commands#dedupe2), [dedupe_max](Commands#dedupe_max), [dedupe_min](Commands#dedupe_min), [default](Commands#default), [edit_dist](Commands#edit_dist), [embed](Commands#embed), [embed_execute](Commands#embed_execute), [embed_execute_end](Commands#embed_execute_end), [end](Commands#end), [erase](Commands#erase), [exclude](Commands#exclude), [export_result](Commands#export_result), [_fail](Commands#_fail), [field_colon](Commands#field_colon), [_file](Commands#_file), [file_attribute](Commands#file_attribute), [frequecy](Commands#frequecy), [function](Commands#function), [_generate](Commands#_generate), [gram](Commands#gram), [group_sequence](Commands#group_sequence), [hash](Commands#hash), [hash_buckets](Commands#hash_buckets), [hash_distribute](Commands#hash_distribute), [ignore](Commands#ignore), [in](Commands#in), [index](Commands#index), [initialize](Commands#initialize), [initialize_all](Commands#initialize_all), [intersect](Commands#intersect), [join](Commands#join), [keep](Commands#keep), [local_compute](Commands#local_compute), [local_dedupe](Commands#local_dedupe), [local_group_sequence](Commands#local_group_sequence), [local_index](Commands#local_index), [local_join](Commands#local_join), [local_join_no_sort](Commands#local_join_no_sort), [local_lookup](Commands#local_lookup), [local_print](Commands#local_print), [local_sort](Commands#local_sort), [lookup](Commands#lookup), [macro](Commands#macro), [macro2](Commands#macro2), [macro_m4](Commands#macro_m4), [max_combinations](Commands#max_combinations), [minimum_closure](Commands#minimum_closure), [minus](Commands#minus), [multi_group_sequence](Commands#multi_group_sequence), [new_tag](Commands#new_tag), [_option](Commands#_option), [parallel](Commands#parallel), [parallel_group_sequence](Commands#parallel_group_sequence), [param_add](Commands#param_add), [print](Commands#print), [print_nl](Commands#print_nl), [print_stats](Commands#print_stats), [project](Commands#project), [project2](Commands#project2), [record_number](Commands#record_number), [rename](Commands#rename), [required](Commands#required), [result](Commands#result), [safe](Commands#safe), [sdiff](Commands#sdiff), [select](Commands#select), [sequence](Commands#sequence), [single](Commands#single), [single_result](Commands#single_result), [single_result_to_all](Commands#single_result_to_all), [sort](Commands#sort), [split](Commands#split), [template](Commands#template), [time](Commands#time), [_trace](Commands#_trace), [tselect](Commands#tselect), [type_check](Commands#type_check), [union](Commands#union), [union2](Commands#union2), [union_add](Commands#union_add), [union_add2](Commands#union_add2), [union_end](Commands#union_end), [use](Commands#use), [validate](Commands#validate), [virtual_project](Commands#virtual_project), [while](Commands#while), [while_change](Commands#while_change), [words](Commands#words), 

# Descriptions:

## add_tag:

add_tag  [JSon](Types#JSon)  Expr

add_tag|DESCBODY
add_tag  [JSon](Types#JSon)  Expr


```Cpp
 //test_add_tag.inp 
/*
test_add_tag.inp
Prototype:
add_tag  [JSon](Types#JSon)  Expr
*/



``` 

___
## after:

after program } Expr

after|DESCBODY
after program } Expr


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

alias|DESCBODY
alias ID  [SafeOrKeep](Types#SafeOrKeep)  ID


```Cpp
 //test_alias.inp 
/*
test_alias.inp
Prototype:
alias ID  [SafeOrKeep](Types#SafeOrKeep)  ID
*/



``` 

___
## all_except:

all_except|PROTOTYPE

all_except|DESCBODY
all_except|PROTOTYPE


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

append_tag|DESCBODY
append_tag|PROTOTYPE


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

as_file|DESCBODY
as_file|PROTOTYPE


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

balance|DESCBODY
balance  [_Expr](Types#_Expr) 


```Cpp
 //test_balance.inp 
/*
test_balance.inp
Prototype:
balance  [_Expr](Types#_Expr) 
*/



``` 

___
## bigendian_project:

bigendian_project [  [ [AttrList](Types#AttrList) 2](Types# [AttrList](Types#AttrList) 2)  ] Expr

bigendian_project|DESCBODY
bigendian_project [  [ [AttrList](Types#AttrList) 2](Types# [AttrList](Types#AttrList) 2)  ] Expr


```Cpp
 //test_bigendian_project.inp 
/*
test_bigendian_project.inp
Prototype:
bigendian_project [  [ [AttrList](Types#AttrList) 2](Types# [AttrList](Types#AttrList) 2)  ] Expr
*/



``` 

___
## blob:

blob ID STRING_CONST  [BlobBody](Types#BlobBody) 
blob ID STRING_CONST STRING_CONST  [BlobBody](Types#BlobBody) 
blob ID  [BlobBody](Types#BlobBody) 

blob|DESCBODY
blob ID STRING_CONST  [BlobBody](Types#BlobBody) 
blob ID STRING_CONST STRING_CONST  [BlobBody](Types#BlobBody) 
blob ID  [BlobBody](Types#BlobBody) 


```Cpp
 //test_blob.inp 
/*
test_blob.inp
Prototype:
blob ID STRING_CONST  [BlobBody](Types#BlobBody) 
blob ID STRING_CONST STRING_CONST  [BlobBody](Types#BlobBody) 
blob ID  [BlobBody](Types#BlobBody) 
*/



``` 

___
## closure:

closure  [_Expr](Types#_Expr) 
closure [ NUMBER_CONST ]  [_Expr](Types#_Expr) 

closure|DESCBODY
closure  [_Expr](Types#_Expr) 
closure [ NUMBER_CONST ]  [_Expr](Types#_Expr) 


```Cpp
 //test_closure.inp 
/*
test_closure.inp
Prototype:
closure  [_Expr](Types#_Expr) 
closure [ NUMBER_CONST ]  [_Expr](Types#_Expr) 
*/



``` 

___
## cluster_sort:

[Hash_buckets](Types#Hash_buckets) cluster_sort [  [IdList](Types#IdList)  ] [  [IdList](Types#IdList)  ]  [_Expr](Types#_Expr) 
[Hash_buckets](Types#Hash_buckets) cluster_sort [  [IdList](Types#IdList)  ] ID  [_Expr](Types#_Expr) 

cluster_sort|DESCBODY
[Hash_buckets](Types#Hash_buckets) cluster_sort [  [IdList](Types#IdList)  ] [  [IdList](Types#IdList)  ]  [_Expr](Types#_Expr) 
[Hash_buckets](Types#Hash_buckets) cluster_sort [  [IdList](Types#IdList)  ] ID  [_Expr](Types#_Expr) 


```Cpp
 //test_cluster_sort.inp 
/*
test_cluster_sort.inp
Prototype:
[Hash_buckets](Types#Hash_buckets) cluster_sort [  [IdList](Types#IdList)  ] [  [IdList](Types#IdList)  ]  [_Expr](Types#_Expr) 
[Hash_buckets](Types#Hash_buckets) cluster_sort [  [IdList](Types#IdList)  ] ID  [_Expr](Types#_Expr) 
*/



``` 

___
## compute:

[Hash_buckets](Types#Hash_buckets) compute [  [ [IdList](Types#IdList) Plus](Types# [IdList](Types#IdList) Plus)  ] [  [ [AttrList](Types#AttrList) 3](Types# [AttrList](Types#AttrList) 3)  ]  [_Expr](Types#_Expr) 

compute|DESCBODY
[Hash_buckets](Types#Hash_buckets) compute [  [ [IdList](Types#IdList) Plus](Types# [IdList](Types#IdList) Plus)  ] [  [ [AttrList](Types#AttrList) 3](Types# [AttrList](Types#AttrList) 3)  ]  [_Expr](Types#_Expr) 


```Cpp
 //test_compute.inp 
/*
test_compute.inp
Prototype:
[Hash_buckets](Types#Hash_buckets) compute [  [ [IdList](Types#IdList) Plus](Types# [IdList](Types#IdList) Plus)  ] [  [ [AttrList](Types#AttrList) 3](Types# [AttrList](Types#AttrList) 3)  ]  [_Expr](Types#_Expr) 
*/



``` 

___
## count:

count|PROTOTYPE

count|DESCBODY
count|PROTOTYPE


```Cpp
 //test_count.inp 
/*
test_count.inp
Prototype:
count|PROTOTYPE
*/



``` 

___
## csv_file:

csv_file ID STRING_CONST [  [Opt [IdList](Types#IdList) ](Types#Opt [IdList](Types#IdList) )  ] (  [FieldList](Types#FieldList)  )

csv_file|DESCBODY
csv_file ID STRING_CONST [  [Opt [IdList](Types#IdList) ](Types#Opt [IdList](Types#IdList) )  ] (  [FieldList](Types#FieldList)  )


```Cpp
 //test_csv_file.inp 
/*
test_csv_file.inp
Prototype:
csv_file ID STRING_CONST [  [Opt [IdList](Types#IdList) ](Types#Opt [IdList](Types#IdList) )  ] (  [FieldList](Types#FieldList)  )
*/



``` 

___
## dedupe:

[Hash_buckets](Types#Hash_buckets) dedupe  [_Expr](Types#_Expr) 
[Hash_buckets](Types#Hash_buckets) dedupe [  [ [IdList](Types#IdList) Plus](Types# [IdList](Types#IdList) Plus)  ]  [_Expr](Types#_Expr) 

dedupe|DESCBODY
[Hash_buckets](Types#Hash_buckets) dedupe  [_Expr](Types#_Expr) 
[Hash_buckets](Types#Hash_buckets) dedupe [  [ [IdList](Types#IdList) Plus](Types# [IdList](Types#IdList) Plus)  ]  [_Expr](Types#_Expr) 


```Cpp
 //test_dedupe.inp 
/*
test_dedupe.inp
Prototype:
[Hash_buckets](Types#Hash_buckets) dedupe  [_Expr](Types#_Expr) 
[Hash_buckets](Types#Hash_buckets) dedupe [  [ [IdList](Types#IdList) Plus](Types# [IdList](Types#IdList) Plus)  ]  [_Expr](Types#_Expr) 
*/



``` 

___
## dedupe2:

[Hash_buckets](Types#Hash_buckets) dedupe2 [  [ [IdList](Types#IdList) Plus](Types# [IdList](Types#IdList) Plus)  ]  [_Expr](Types#_Expr) 

dedupe2|DESCBODY
[Hash_buckets](Types#Hash_buckets) dedupe2 [  [ [IdList](Types#IdList) Plus](Types# [IdList](Types#IdList) Plus)  ]  [_Expr](Types#_Expr) 


```Cpp
 //test_dedupe2.inp 
/*
test_dedupe2.inp
Prototype:
[Hash_buckets](Types#Hash_buckets) dedupe2 [  [ [IdList](Types#IdList) Plus](Types# [IdList](Types#IdList) Plus)  ]  [_Expr](Types#_Expr) 
*/



``` 

___
## dedupe_max:

[Hash_buckets](Types#Hash_buckets) dedupe_max [  [ [IdList](Types#IdList) Plus](Types# [IdList](Types#IdList) Plus)  ] [  [IdList](Types#IdList)  ]  [_Expr](Types#_Expr) 

dedupe_max|DESCBODY
[Hash_buckets](Types#Hash_buckets) dedupe_max [  [ [IdList](Types#IdList) Plus](Types# [IdList](Types#IdList) Plus)  ] [  [IdList](Types#IdList)  ]  [_Expr](Types#_Expr) 


```Cpp
 //test_dedupe_max.inp 
/*
test_dedupe_max.inp
Prototype:
[Hash_buckets](Types#Hash_buckets) dedupe_max [  [ [IdList](Types#IdList) Plus](Types# [IdList](Types#IdList) Plus)  ] [  [IdList](Types#IdList)  ]  [_Expr](Types#_Expr) 
*/



``` 

___
## dedupe_min:

[Hash_buckets](Types#Hash_buckets) dedupe_min [  [ [IdList](Types#IdList) Plus](Types# [IdList](Types#IdList) Plus)  ] [  [IdList](Types#IdList)  ]  [_Expr](Types#_Expr) 

dedupe_min|DESCBODY
[Hash_buckets](Types#Hash_buckets) dedupe_min [  [ [IdList](Types#IdList) Plus](Types# [IdList](Types#IdList) Plus)  ] [  [IdList](Types#IdList)  ]  [_Expr](Types#_Expr) 


```Cpp
 //test_dedupe_min.inp 
/*
test_dedupe_min.inp
Prototype:
[Hash_buckets](Types#Hash_buckets) dedupe_min [  [ [IdList](Types#IdList) Plus](Types# [IdList](Types#IdList) Plus)  ] [  [IdList](Types#IdList)  ]  [_Expr](Types#_Expr) 
*/



``` 

___
## default:

default|PROTOTYPE

default|DESCBODY
default|PROTOTYPE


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

edit_dist|DESCBODY
edit_dist|PROTOTYPE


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

embed|DESCBODY
embed _FILE ID [  [Opt [IdList](Types#IdList) ](Types#Opt [IdList](Types#IdList) )  ] (  [FieldList](Types#FieldList)  )
embed _FILE  [ALIAS_ID](Types#ALIAS_ID)  AS_FILE  [ID_T](Types#ID_T) 
embed _FILE  [ALIAS_ID](Types#ALIAS_ID)  AS_FILE  [ID_T](Types#ID_T)  (  [ [AttrList](Types#AttrList) 4](Types# [AttrList](Types#AttrList) 4)  )
embed _FILE  [ALIAS_ID](Types#ALIAS_ID)  (  [ [ [AttrList](Types#AttrList) 4](Types# [AttrList](Types#AttrList) 4) List](Types# [ [AttrList](Types#AttrList) 4](Types# [AttrList](Types#AttrList) 4) List)  )
embed STRING_CONST


```Cpp
 //test_embed.inp 
/*
test_embed.inp
Prototype:
embed _FILE ID [  [Opt [IdList](Types#IdList) ](Types#Opt [IdList](Types#IdList) )  ] (  [FieldList](Types#FieldList)  )
embed _FILE  [ALIAS_ID](Types#ALIAS_ID)  AS_FILE  [ID_T](Types#ID_T) 
embed _FILE  [ALIAS_ID](Types#ALIAS_ID)  AS_FILE  [ID_T](Types#ID_T)  (  [ [AttrList](Types#AttrList) 4](Types# [AttrList](Types#AttrList) 4)  )
embed _FILE  [ALIAS_ID](Types#ALIAS_ID)  (  [ [ [AttrList](Types#AttrList) 4](Types# [AttrList](Types#AttrList) 4) List](Types# [ [AttrList](Types#AttrList) 4](Types# [AttrList](Types#AttrList) 4) List)  )
embed STRING_CONST
*/



``` 

___
## embed_execute:

embed_execute STRING_CONST

embed_execute|DESCBODY
embed_execute STRING_CONST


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

embed_execute_end|DESCBODY
embed_execute_end STRING_CONST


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

end|DESCBODY
end|PROTOTYPE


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

erase|DESCBODY
erase  [StringConsts](Types#StringConsts) 
erase  [IdList](Types#IdList) 


```Cpp
 //test_erase.inp 
/*
test_erase.inp
Prototype:
erase  [StringConsts](Types#StringConsts) 
erase  [IdList](Types#IdList) 
*/



``` 

___
## exclude:

exclude [  [AttrList](Types#AttrList)  ] Expr

exclude|DESCBODY
exclude [  [AttrList](Types#AttrList)  ] Expr


```Cpp
 //test_exclude.inp 
/*
test_exclude.inp
Prototype:
exclude [  [AttrList](Types#AttrList)  ] Expr
*/



``` 

___
## export_result:

export_result STRING_CONST Query

export_result|DESCBODY
export_result STRING_CONST Query


```Cpp
 //test_export_result.inp 
/*
test_export_result.inp
Prototype:
export_result STRING_CONST Query
*/



``` 

___
## _fail:

_fail|PROTOTYPE

_fail|DESCBODY
_fail|PROTOTYPE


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

field_colon|DESCBODY
field_colon|PROTOTYPE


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

_file|DESCBODY
_file ID STRING_CONST [  [Opt [IdList](Types#IdList) ](Types#Opt [IdList](Types#IdList) )  ] (  [FieldList](Types#FieldList)  )  [InitalizeFile](Types#InitalizeFile) 
_file ID [  [Opt [IdList](Types#IdList) ](Types#Opt [IdList](Types#IdList) )  ] (  [FieldList](Types#FieldList)  )  [InitalizeFile](Types#InitalizeFile) 


```Cpp
 //test__file.inp 
/*
test__file.inp
Prototype:
_file ID STRING_CONST [  [Opt [IdList](Types#IdList) ](Types#Opt [IdList](Types#IdList) )  ] (  [FieldList](Types#FieldList)  )  [InitalizeFile](Types#InitalizeFile) 
_file ID [  [Opt [IdList](Types#IdList) ](Types#Opt [IdList](Types#IdList) )  ] (  [FieldList](Types#FieldList)  )  [InitalizeFile](Types#InitalizeFile) 
*/



``` 

___
## file_attribute:

file_attribute ID [ NUMBER_CONST ]
file_attribute [  [Condition](Types#Condition)  ]

file_attribute|DESCBODY
file_attribute ID [ NUMBER_CONST ]
file_attribute [  [Condition](Types#Condition)  ]


```Cpp
 //test_file_attribute.inp 
/*
test_file_attribute.inp
Prototype:
file_attribute ID [ NUMBER_CONST ]
file_attribute [  [Condition](Types#Condition)  ]
*/



``` 

___
## frequecy:

[Hash_buckets](Types#Hash_buckets) frequecy  [_Expr](Types#_Expr) 
[Hash_buckets](Types#Hash_buckets) frequecy [  [ [IdList](Types#IdList) Plus](Types# [IdList](Types#IdList) Plus)  ]  [_Expr](Types#_Expr) 

frequecy|DESCBODY
[Hash_buckets](Types#Hash_buckets) frequecy  [_Expr](Types#_Expr) 
[Hash_buckets](Types#Hash_buckets) frequecy [  [ [IdList](Types#IdList) Plus](Types# [IdList](Types#IdList) Plus)  ]  [_Expr](Types#_Expr) 


```Cpp
 //test_frequecy.inp 
/*
test_frequecy.inp
Prototype:
[Hash_buckets](Types#Hash_buckets) frequecy  [_Expr](Types#_Expr) 
[Hash_buckets](Types#Hash_buckets) frequecy [  [ [IdList](Types#IdList) Plus](Types# [IdList](Types#IdList) Plus)  ]  [_Expr](Types#_Expr) 
*/



``` 

___
## function:

function ID (  [IdList](Types#IdList)  ) STRING_CONST

function|DESCBODY
function ID (  [IdList](Types#IdList)  ) STRING_CONST


```Cpp
 //test_function.inp 
/*
test_function.inp
Prototype:
function ID (  [IdList](Types#IdList)  ) STRING_CONST
*/



``` 

___
## _generate:

_generate|PROTOTYPE

_generate|DESCBODY
_generate|PROTOTYPE


```Cpp
 //test__generate.inp 
/*
test__generate.inp
Prototype:
_generate|PROTOTYPE
*/



``` 

___
## gram:

gram [ NUMBER_CONST ,  [IdList](Types#IdList)  ] [  [IdList](Types#IdList)  ]

gram|DESCBODY
gram [ NUMBER_CONST ,  [IdList](Types#IdList)  ] [  [IdList](Types#IdList)  ]


```Cpp
 //test_gram.inp 
/*
test_gram.inp
Prototype:
gram [ NUMBER_CONST ,  [IdList](Types#IdList)  ] [  [IdList](Types#IdList)  ]
*/



``` 

___
## group_sequence:

[Hash_buckets](Types#Hash_buckets) group_sequence [  [ [AttrList](Types#AttrList) 2](Types# [AttrList](Types#AttrList) 2)  ] ID [  [ [IdList](Types#IdList) Plus](Types# [IdList](Types#IdList) Plus)  ]  [_Expr](Types#_Expr) 
[Hash_buckets](Types#Hash_buckets) group_sequence [  [ [AttrList](Types#AttrList) 2](Types# [AttrList](Types#AttrList) 2)  ] ID [  [ [IdList](Types#IdList) Plus](Types# [IdList](Types#IdList) Plus)  ] [  [ [ [IdList](Types#IdList) S](Types# [IdList](Types#IdList) S) Ex](Types# [ [IdList](Types#IdList) S](Types# [IdList](Types#IdList) S) Ex)  ]  [_Expr](Types#_Expr) 

group_sequence|DESCBODY
[Hash_buckets](Types#Hash_buckets) group_sequence [  [ [AttrList](Types#AttrList) 2](Types# [AttrList](Types#AttrList) 2)  ] ID [  [ [IdList](Types#IdList) Plus](Types# [IdList](Types#IdList) Plus)  ]  [_Expr](Types#_Expr) 
[Hash_buckets](Types#Hash_buckets) group_sequence [  [ [AttrList](Types#AttrList) 2](Types# [AttrList](Types#AttrList) 2)  ] ID [  [ [IdList](Types#IdList) Plus](Types# [IdList](Types#IdList) Plus)  ] [  [ [ [IdList](Types#IdList) S](Types# [IdList](Types#IdList) S) Ex](Types# [ [IdList](Types#IdList) S](Types# [IdList](Types#IdList) S) Ex)  ]  [_Expr](Types#_Expr) 


```Cpp
 //test_group_sequence.inp 
/*
test_group_sequence.inp
Prototype:
[Hash_buckets](Types#Hash_buckets) group_sequence [  [ [AttrList](Types#AttrList) 2](Types# [AttrList](Types#AttrList) 2)  ] ID [  [ [IdList](Types#IdList) Plus](Types# [IdList](Types#IdList) Plus)  ]  [_Expr](Types#_Expr) 
[Hash_buckets](Types#Hash_buckets) group_sequence [  [ [AttrList](Types#AttrList) 2](Types# [AttrList](Types#AttrList) 2)  ] ID [  [ [IdList](Types#IdList) Plus](Types# [IdList](Types#IdList) Plus)  ] [  [ [ [IdList](Types#IdList) S](Types# [IdList](Types#IdList) S) Ex](Types# [ [IdList](Types#IdList) S](Types# [IdList](Types#IdList) S) Ex)  ]  [_Expr](Types#_Expr) 
*/



``` 

___
## hash:

hash|PROTOTYPE

hash|DESCBODY
hash|PROTOTYPE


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

hash_buckets|DESCBODY
hash_buckets|PROTOTYPE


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

hash_distribute|DESCBODY
hash_distribute [  [IdList](Types#IdList)  ]  [NodeRanges](Types#NodeRanges)   [_Expr](Types#_Expr) 
hash_distribute [ ]  [NodeRanges](Types#NodeRanges)   [_Expr](Types#_Expr) 


```Cpp
 //test_hash_distribute.inp 
/*
test_hash_distribute.inp
Prototype:
hash_distribute [  [IdList](Types#IdList)  ]  [NodeRanges](Types#NodeRanges)   [_Expr](Types#_Expr) 
hash_distribute [ ]  [NodeRanges](Types#NodeRanges)   [_Expr](Types#_Expr) 
*/



``` 

___
## ignore:

ignore [  [IdList](Types#IdList)  ] Expr

ignore|DESCBODY
ignore [  [IdList](Types#IdList)  ] Expr


```Cpp
 //test_ignore.inp 
/*
test_ignore.inp
Prototype:
ignore [  [IdList](Types#IdList)  ] Expr
*/



``` 

___
## in:

in|PROTOTYPE

in|DESCBODY
in|PROTOTYPE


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

index|DESCBODY
index ID [  [IdList](Types#IdList)  ]  [_Expr](Types#_Expr) 


```Cpp
 //test_index.inp 
/*
test_index.inp
Prototype:
index ID [  [IdList](Types#IdList)  ]  [_Expr](Types#_Expr) 
*/



``` 

___
## initialize:

initialize|PROTOTYPE

initialize|DESCBODY
initialize|PROTOTYPE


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

initialize_all|DESCBODY
initialize_all|PROTOTYPE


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

intersect|DESCBODY
intersect|PROTOTYPE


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

join|DESCBODY
join|PROTOTYPE


```Cpp
 //test_join.inp 
/*
test_join.inp
Prototype:
join|PROTOTYPE
*/



``` 

___
## keep:

keep  [ [IdList](Types#IdList) A](Types# [IdList](Types#IdList) A) 

keep|DESCBODY
keep  [ [IdList](Types#IdList) A](Types# [IdList](Types#IdList) A) 


```Cpp
 //test_keep.inp 
/*
test_keep.inp
Prototype:
keep  [ [IdList](Types#IdList) A](Types# [IdList](Types#IdList) A) 
*/



``` 

___
## local_compute:

local_compute [  [ [IdList](Types#IdList) Plus](Types# [IdList](Types#IdList) Plus)  ] [  [ [AttrList](Types#AttrList) 3](Types# [AttrList](Types#AttrList) 3)  ]  [_Expr](Types#_Expr) 

local_compute|DESCBODY
local_compute [  [ [IdList](Types#IdList) Plus](Types# [IdList](Types#IdList) Plus)  ] [  [ [AttrList](Types#AttrList) 3](Types# [AttrList](Types#AttrList) 3)  ]  [_Expr](Types#_Expr) 


```Cpp
 //test_local_compute.inp 
/*
test_local_compute.inp
Prototype:
local_compute [  [ [IdList](Types#IdList) Plus](Types# [IdList](Types#IdList) Plus)  ] [  [ [AttrList](Types#AttrList) 3](Types# [AttrList](Types#AttrList) 3)  ]  [_Expr](Types#_Expr) 
*/



``` 

___
## local_dedupe:

local_dedupe [  [ [IdList](Types#IdList) Plus](Types# [IdList](Types#IdList) Plus)  ]  [_Expr](Types#_Expr) 
local_dedupe  [_Expr](Types#_Expr) 

local_dedupe|DESCBODY
local_dedupe [  [ [IdList](Types#IdList) Plus](Types# [IdList](Types#IdList) Plus)  ]  [_Expr](Types#_Expr) 
local_dedupe  [_Expr](Types#_Expr) 


```Cpp
 //test_local_dedupe.inp 
/*
test_local_dedupe.inp
Prototype:
local_dedupe [  [ [IdList](Types#IdList) Plus](Types# [IdList](Types#IdList) Plus)  ]  [_Expr](Types#_Expr) 
local_dedupe  [_Expr](Types#_Expr) 
*/



``` 

___
## local_group_sequence:

[Hash_buckets](Types#Hash_buckets) local_group_sequence [  [ [AttrList](Types#AttrList) 2](Types# [AttrList](Types#AttrList) 2)  ] ID [  [ [IdList](Types#IdList) Plus](Types# [IdList](Types#IdList) Plus)  ]  [_Expr](Types#_Expr) 
[Hash_buckets](Types#Hash_buckets) local_group_sequence [  [ [AttrList](Types#AttrList) 2](Types# [AttrList](Types#AttrList) 2)  ] ID [  [ [IdList](Types#IdList) Plus](Types# [IdList](Types#IdList) Plus)  ] [  [ [ [IdList](Types#IdList) S](Types# [IdList](Types#IdList) S) Ex](Types# [ [IdList](Types#IdList) S](Types# [IdList](Types#IdList) S) Ex)  ]  [_Expr](Types#_Expr) 

local_group_sequence|DESCBODY
[Hash_buckets](Types#Hash_buckets) local_group_sequence [  [ [AttrList](Types#AttrList) 2](Types# [AttrList](Types#AttrList) 2)  ] ID [  [ [IdList](Types#IdList) Plus](Types# [IdList](Types#IdList) Plus)  ]  [_Expr](Types#_Expr) 
[Hash_buckets](Types#Hash_buckets) local_group_sequence [  [ [AttrList](Types#AttrList) 2](Types# [AttrList](Types#AttrList) 2)  ] ID [  [ [IdList](Types#IdList) Plus](Types# [IdList](Types#IdList) Plus)  ] [  [ [ [IdList](Types#IdList) S](Types# [IdList](Types#IdList) S) Ex](Types# [ [IdList](Types#IdList) S](Types# [IdList](Types#IdList) S) Ex)  ]  [_Expr](Types#_Expr) 


```Cpp
 //test_local_group_sequence.inp 
/*
test_local_group_sequence.inp
Prototype:
[Hash_buckets](Types#Hash_buckets) local_group_sequence [  [ [AttrList](Types#AttrList) 2](Types# [AttrList](Types#AttrList) 2)  ] ID [  [ [IdList](Types#IdList) Plus](Types# [IdList](Types#IdList) Plus)  ]  [_Expr](Types#_Expr) 
[Hash_buckets](Types#Hash_buckets) local_group_sequence [  [ [AttrList](Types#AttrList) 2](Types# [AttrList](Types#AttrList) 2)  ] ID [  [ [IdList](Types#IdList) Plus](Types# [IdList](Types#IdList) Plus)  ] [  [ [ [IdList](Types#IdList) S](Types# [IdList](Types#IdList) S) Ex](Types# [ [IdList](Types#IdList) S](Types# [IdList](Types#IdList) S) Ex)  ]  [_Expr](Types#_Expr) 
*/



``` 

___
## local_index:

local_index ID [  [IdList](Types#IdList)  ]  [_Expr](Types#_Expr) 

local_index|DESCBODY
local_index ID [  [IdList](Types#IdList)  ]  [_Expr](Types#_Expr) 


```Cpp
 //test_local_index.inp 
/*
test_local_index.inp
Prototype:
local_index ID [  [IdList](Types#IdList)  ]  [_Expr](Types#_Expr) 
*/



``` 

___
## local_join:

local_join|PROTOTYPE

local_join|DESCBODY
local_join|PROTOTYPE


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

local_join_no_sort|DESCBODY
local_join_no_sort|PROTOTYPE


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

local_lookup|DESCBODY
local_lookup ID [  [IdList](Types#IdList)  ]  [_Expr](Types#_Expr) 


```Cpp
 //test_local_lookup.inp 
/*
test_local_lookup.inp
Prototype:
local_lookup ID [  [IdList](Types#IdList)  ]  [_Expr](Types#_Expr) 
*/



``` 

___
## local_print:

local_print STRING_CONST Query
local_print Query
local_print COUNT Query
local_print [  [SNC](Types#SNC)  , NUMBER_CONST ] Query
local_print [  [SNC](Types#SNC)  , NUMBER_CONST ] STRING_CONST Query

local_print|DESCBODY
local_print STRING_CONST Query
local_print Query
local_print COUNT Query
local_print [  [SNC](Types#SNC)  , NUMBER_CONST ] Query
local_print [  [SNC](Types#SNC)  , NUMBER_CONST ] STRING_CONST Query


```Cpp
 //test_local_print.inp 
/*
test_local_print.inp
Prototype:
local_print STRING_CONST Query
local_print Query
local_print COUNT Query
local_print [  [SNC](Types#SNC)  , NUMBER_CONST ] Query
local_print [  [SNC](Types#SNC)  , NUMBER_CONST ] STRING_CONST Query
*/



``` 

___
## local_sort:

local_sort [  [ [IdList](Types#IdList) S](Types# [IdList](Types#IdList) S)  ]  [_Expr](Types#_Expr) 

local_sort|DESCBODY
local_sort [  [ [IdList](Types#IdList) S](Types# [IdList](Types#IdList) S)  ]  [_Expr](Types#_Expr) 


```Cpp
 //test_local_sort.inp 
/*
test_local_sort.inp
Prototype:
local_sort [  [ [IdList](Types#IdList) S](Types# [IdList](Types#IdList) S)  ]  [_Expr](Types#_Expr) 
*/



``` 

___
## lookup:

lookup ID [  [IdList](Types#IdList)  ]  [_Expr](Types#_Expr) 

lookup|DESCBODY
lookup ID [  [IdList](Types#IdList)  ]  [_Expr](Types#_Expr) 


```Cpp
 //test_lookup.inp 
/*
test_lookup.inp
Prototype:
lookup ID [  [IdList](Types#IdList)  ]  [_Expr](Types#_Expr) 
*/



``` 

___
## macro:

macro|PROTOTYPE

macro|DESCBODY
macro|PROTOTYPE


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

macro2|DESCBODY
macro2|PROTOTYPE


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

macro_m4|DESCBODY
macro_m4|PROTOTYPE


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

max_combinations|DESCBODY
max_combinations|PROTOTYPE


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

minimum_closure|DESCBODY
minimum_closure  [_Expr](Types#_Expr) 
minimum_closure [ NUMBER_CONST ]  [_Expr](Types#_Expr) 


```Cpp
 //test_minimum_closure.inp 
/*
test_minimum_closure.inp
Prototype:
minimum_closure  [_Expr](Types#_Expr) 
minimum_closure [ NUMBER_CONST ]  [_Expr](Types#_Expr) 
*/



``` 

___
## minus:

minus|PROTOTYPE

minus|DESCBODY
minus|PROTOTYPE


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

[Hash_buckets](Types#Hash_buckets) multi_group_sequence [  [FieldList](Types#FieldList)  ] ID [  [IdList](Types#IdList)  ] [ ExprList2 ]

multi_group_sequence|DESCBODY
[Hash_buckets](Types#Hash_buckets) multi_group_sequence [  [FieldList](Types#FieldList)  ] ID [  [IdList](Types#IdList)  ] [ ExprList2 ]


```Cpp
 //test_multi_group_sequence.inp 
/*
test_multi_group_sequence.inp
Prototype:
[Hash_buckets](Types#Hash_buckets) multi_group_sequence [  [FieldList](Types#FieldList)  ] ID [  [IdList](Types#IdList)  ] [ ExprList2 ]
*/



``` 

___
## new_tag:

new_tag  [JSon](Types#JSon)  Expr

new_tag|DESCBODY
new_tag  [JSon](Types#JSon)  Expr


```Cpp
 //test_new_tag.inp 
/*
test_new_tag.inp
Prototype:
new_tag  [JSon](Types#JSon)  Expr
*/



``` 

___
## _option:

_option (  [StringConsts](Types#StringConsts)  )

_option|DESCBODY
_option (  [StringConsts](Types#StringConsts)  )


```Cpp
 //test__option.inp 
/*
test__option.inp
Prototype:
_option (  [StringConsts](Types#StringConsts)  )
*/



``` 

___
## parallel:

parallel PROJECT [  [ [AttrList](Types#AttrList) 2](Types# [AttrList](Types#AttrList) 2)  ] Expr
parallel ID ID PROJECT [  [ [AttrList](Types#AttrList) 2](Types# [AttrList](Types#AttrList) 2)  ] Expr

parallel|DESCBODY
parallel PROJECT [  [ [AttrList](Types#AttrList) 2](Types# [AttrList](Types#AttrList) 2)  ] Expr
parallel ID ID PROJECT [  [ [AttrList](Types#AttrList) 2](Types# [AttrList](Types#AttrList) 2)  ] Expr


```Cpp
 //test_parallel.inp 
/*
test_parallel.inp
Prototype:
parallel PROJECT [  [ [AttrList](Types#AttrList) 2](Types# [AttrList](Types#AttrList) 2)  ] Expr
parallel ID ID PROJECT [  [ [AttrList](Types#AttrList) 2](Types# [AttrList](Types#AttrList) 2)  ] Expr
*/



``` 

___
## parallel_group_sequence:

[Hash_buckets](Types#Hash_buckets) parallel_group_sequence [  [ [AttrList](Types#AttrList) 2](Types# [AttrList](Types#AttrList) 2)  ] ID [  [ [IdList](Types#IdList) Plus](Types# [IdList](Types#IdList) Plus)  ]  [_Expr](Types#_Expr) 
[Hash_buckets](Types#Hash_buckets) parallel_group_sequence [  [ [AttrList](Types#AttrList) 2](Types# [AttrList](Types#AttrList) 2)  ] ID [  [ [IdList](Types#IdList) Plus](Types# [IdList](Types#IdList) Plus)  ] [  [ [ [IdList](Types#IdList) S](Types# [IdList](Types#IdList) S) Ex](Types# [ [IdList](Types#IdList) S](Types# [IdList](Types#IdList) S) Ex)  ]  [_Expr](Types#_Expr) 

parallel_group_sequence|DESCBODY
[Hash_buckets](Types#Hash_buckets) parallel_group_sequence [  [ [AttrList](Types#AttrList) 2](Types# [AttrList](Types#AttrList) 2)  ] ID [  [ [IdList](Types#IdList) Plus](Types# [IdList](Types#IdList) Plus)  ]  [_Expr](Types#_Expr) 
[Hash_buckets](Types#Hash_buckets) parallel_group_sequence [  [ [AttrList](Types#AttrList) 2](Types# [AttrList](Types#AttrList) 2)  ] ID [  [ [IdList](Types#IdList) Plus](Types# [IdList](Types#IdList) Plus)  ] [  [ [ [IdList](Types#IdList) S](Types# [IdList](Types#IdList) S) Ex](Types# [ [IdList](Types#IdList) S](Types# [IdList](Types#IdList) S) Ex)  ]  [_Expr](Types#_Expr) 


```Cpp
 //test_parallel_group_sequence.inp 
/*
test_parallel_group_sequence.inp
Prototype:
[Hash_buckets](Types#Hash_buckets) parallel_group_sequence [  [ [AttrList](Types#AttrList) 2](Types# [AttrList](Types#AttrList) 2)  ] ID [  [ [IdList](Types#IdList) Plus](Types# [IdList](Types#IdList) Plus)  ]  [_Expr](Types#_Expr) 
[Hash_buckets](Types#Hash_buckets) parallel_group_sequence [  [ [AttrList](Types#AttrList) 2](Types# [AttrList](Types#AttrList) 2)  ] ID [  [ [IdList](Types#IdList) Plus](Types# [IdList](Types#IdList) Plus)  ] [  [ [ [IdList](Types#IdList) S](Types# [IdList](Types#IdList) S) Ex](Types# [ [IdList](Types#IdList) S](Types# [IdList](Types#IdList) S) Ex)  ]  [_Expr](Types#_Expr) 
*/



``` 

___
## param_add:

param_add ID STRING_CONST

param_add|DESCBODY
param_add ID STRING_CONST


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

print|DESCBODY
print Query
print COUNT Query
print STRING_CONST Query
print STRING_CONST
print [  [SNC](Types#SNC)  , NUMBER_CONST ] Query
print [  [SNC](Types#SNC)  , NUMBER_CONST ] STRING_CONST Query
print TIME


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

print_nl|DESCBODY
print_nl STRING_CONST


```Cpp
 //test_print_nl.inp 
/*
test_print_nl.inp
Prototype:
print_nl STRING_CONST
*/



``` 

___
## print_stats:

print_stats  [ID_T](Types#ID_T) 

print_stats|DESCBODY
print_stats  [ID_T](Types#ID_T) 


```Cpp
 //test_print_stats.inp 
/*
test_print_stats.inp
Prototype:
print_stats  [ID_T](Types#ID_T) 
*/



``` 

___
## project:

project [  [AttrList](Types#AttrList)  ] Expr

project|DESCBODY
project [  [AttrList](Types#AttrList)  ] Expr


```Cpp
 //test_project.inp 
/*
test_project.inp
Prototype:
project [  [AttrList](Types#AttrList)  ] Expr
*/



``` 

___
## project2:

project2 [  [ [AttrList](Types#AttrList) 2](Types# [AttrList](Types#AttrList) 2)  ] Expr

project2|DESCBODY
project2 [  [ [AttrList](Types#AttrList) 2](Types# [AttrList](Types#AttrList) 2)  ] Expr


```Cpp
 //test_project2.inp 
/*
test_project2.inp
Prototype:
project2 [  [ [AttrList](Types#AttrList) 2](Types# [AttrList](Types#AttrList) 2)  ] Expr
*/



``` 

___
## record_number:

record_number [ NUMBER_CONST ] Expr
record_number [ NUMBER_CONST , NUMBER_CONST ] Expr

record_number|DESCBODY
record_number [ NUMBER_CONST ] Expr
record_number [ NUMBER_CONST , NUMBER_CONST ] Expr


```Cpp
 //test_record_number.inp 
/*
test_record_number.inp
Prototype:
record_number [ NUMBER_CONST ] Expr
record_number [ NUMBER_CONST , NUMBER_CONST ] Expr
*/



``` 

___
## rename:

rename [  [RenameList](Types#RenameList)  ] Expr

rename|DESCBODY
rename [  [RenameList](Types#RenameList)  ] Expr


```Cpp
 //test_rename.inp 
/*
test_rename.inp
Prototype:
rename [  [RenameList](Types#RenameList)  ] Expr
*/



``` 

___
## required:

required|PROTOTYPE

required|DESCBODY
required|PROTOTYPE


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

result|DESCBODY
result  [ALIAS_ID](Types#ALIAS_ID)  STRING_CONST STRING_CONST Query
result  [ALIAS_ID](Types#ALIAS_ID)  Query


```Cpp
 //test_result.inp 
/*
test_result.inp
Prototype:
result  [ALIAS_ID](Types#ALIAS_ID)  STRING_CONST STRING_CONST Query
result  [ALIAS_ID](Types#ALIAS_ID)  Query
*/



``` 

___
## safe:

safe  [ [IdList](Types#IdList) A](Types# [IdList](Types#IdList) A) 

safe|DESCBODY
safe  [ [IdList](Types#IdList) A](Types# [IdList](Types#IdList) A) 


```Cpp
 //test_safe.inp 
/*
test_safe.inp
Prototype:
safe  [ [IdList](Types#IdList) A](Types# [IdList](Types#IdList) A) 
*/



``` 

___
## sdiff:

sdiff|PROTOTYPE

sdiff|DESCBODY
sdiff|PROTOTYPE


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

select|DESCBODY
select [  [Condition](Types#Condition)  ] Expr


```Cpp
 //test_select.inp 
/*
test_select.inp
Prototype:
select [  [Condition](Types#Condition)  ] Expr
*/



``` 

___
## sequence:

sequence [  [ [AttrList](Types#AttrList) 2](Types# [AttrList](Types#AttrList) 2)  ] ID Expr

sequence|DESCBODY
sequence [  [ [AttrList](Types#AttrList) 2](Types# [AttrList](Types#AttrList) 2)  ] ID Expr


```Cpp
 //test_sequence.inp 
/*
test_sequence.inp
Prototype:
sequence [  [ [AttrList](Types#AttrList) 2](Types# [AttrList](Types#AttrList) 2)  ] ID Expr
*/



``` 

___
## single:

single|PROTOTYPE

single|DESCBODY
single|PROTOTYPE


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

single_result|DESCBODY
single_result  [ALIAS_ID](Types#ALIAS_ID)  STRING_CONST Query
single_result  [ALIAS_ID](Types#ALIAS_ID)  STRING_CONST STRING_CONST Query
single_result  [ALIAS_ID](Types#ALIAS_ID)  Query


```Cpp
 //test_single_result.inp 
/*
test_single_result.inp
Prototype:
single_result  [ALIAS_ID](Types#ALIAS_ID)  STRING_CONST Query
single_result  [ALIAS_ID](Types#ALIAS_ID)  STRING_CONST STRING_CONST Query
single_result  [ALIAS_ID](Types#ALIAS_ID)  Query
*/



``` 

___
## single_result_to_all:

single_result_to_all  [ALIAS_ID](Types#ALIAS_ID)  STRING_CONST Query
single_result_to_all  [ALIAS_ID](Types#ALIAS_ID)  STRING_CONST STRING_CONST Query
single_result_to_all  [ALIAS_ID](Types#ALIAS_ID)  Query

single_result_to_all|DESCBODY
single_result_to_all  [ALIAS_ID](Types#ALIAS_ID)  STRING_CONST Query
single_result_to_all  [ALIAS_ID](Types#ALIAS_ID)  STRING_CONST STRING_CONST Query
single_result_to_all  [ALIAS_ID](Types#ALIAS_ID)  Query


```Cpp
 //test_single_result_to_all.inp 
/*
test_single_result_to_all.inp
Prototype:
single_result_to_all  [ALIAS_ID](Types#ALIAS_ID)  STRING_CONST Query
single_result_to_all  [ALIAS_ID](Types#ALIAS_ID)  STRING_CONST STRING_CONST Query
single_result_to_all  [ALIAS_ID](Types#ALIAS_ID)  Query
*/



``` 

___
## sort:

sort [  [ [IdList](Types#IdList) S](Types# [IdList](Types#IdList) S)  ]  [_Expr](Types#_Expr) 

sort|DESCBODY
sort [  [ [IdList](Types#IdList) S](Types# [IdList](Types#IdList) S)  ]  [_Expr](Types#_Expr) 


```Cpp
 //test_sort.inp 
/*
test_sort.inp
Prototype:
sort [  [ [IdList](Types#IdList) S](Types# [IdList](Types#IdList) S)  ]  [_Expr](Types#_Expr) 
*/



``` 

___
## split:

split  [ALIAS_ID](Types#ALIAS_ID)   [Opt [StringConsts](Types#StringConsts) ](Types#Opt [StringConsts](Types#StringConsts) )  [  [Condition](Types#Condition)  ]  [ALIAS_ID](Types#ALIAS_ID)   [Opt [StringConsts](Types#StringConsts) ](Types#Opt [StringConsts](Types#StringConsts) )  Query
split  [ALIAS_ID](Types#ALIAS_ID)   [Opt [StringConsts](Types#StringConsts) ](Types#Opt [StringConsts](Types#StringConsts) )  Query

split|DESCBODY
split  [ALIAS_ID](Types#ALIAS_ID)   [Opt [StringConsts](Types#StringConsts) ](Types#Opt [StringConsts](Types#StringConsts) )  [  [Condition](Types#Condition)  ]  [ALIAS_ID](Types#ALIAS_ID)   [Opt [StringConsts](Types#StringConsts) ](Types#Opt [StringConsts](Types#StringConsts) )  Query
split  [ALIAS_ID](Types#ALIAS_ID)   [Opt [StringConsts](Types#StringConsts) ](Types#Opt [StringConsts](Types#StringConsts) )  Query


```Cpp
 //test_split.inp 
/*
test_split.inp
Prototype:
split  [ALIAS_ID](Types#ALIAS_ID)   [Opt [StringConsts](Types#StringConsts) ](Types#Opt [StringConsts](Types#StringConsts) )  [  [Condition](Types#Condition)  ]  [ALIAS_ID](Types#ALIAS_ID)   [Opt [StringConsts](Types#StringConsts) ](Types#Opt [StringConsts](Types#StringConsts) )  Query
split  [ALIAS_ID](Types#ALIAS_ID)   [Opt [StringConsts](Types#StringConsts) ](Types#Opt [StringConsts](Types#StringConsts) )  Query
*/



``` 

___
## template:

template|PROTOTYPE

template|DESCBODY
template|PROTOTYPE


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

time|DESCBODY
time|PROTOTYPE


```Cpp
 //test_time.inp 
/*
test_time.inp
Prototype:
time|PROTOTYPE
*/



``` 

___
## _trace:

_trace [  [Condition](Types#Condition)  ]

_trace|DESCBODY
_trace [  [Condition](Types#Condition)  ]


```Cpp
 //test__trace.inp 
/*
test__trace.inp
Prototype:
_trace [  [Condition](Types#Condition)  ]
*/



``` 

___
## tselect:

tselect|PROTOTYPE

tselect|DESCBODY
tselect|PROTOTYPE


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

type_check|DESCBODY
type_check [  [TypeDef](Types#TypeDef)  , ID ]  [ID_T](Types#ID_T) 


```Cpp
 //test_type_check.inp 
/*
test_type_check.inp
Prototype:
type_check [  [TypeDef](Types#TypeDef)  , ID ]  [ID_T](Types#ID_T) 
*/



``` 

___
## union:

union|PROTOTYPE

union|DESCBODY
union|PROTOTYPE


```Cpp
 //test_union.inp 
/*
test_union.inp
Prototype:
union|PROTOTYPE
*/



``` 

___
## union2:

union2|PROTOTYPE

union2|DESCBODY
union2|PROTOTYPE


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

union_add|DESCBODY
union_add ID Query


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

union_add2|DESCBODY
union_add2 ID Query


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

union_end|DESCBODY
union_end ID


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

use|DESCBODY
use  [StringConsts](Types#StringConsts) 


```Cpp
 //test_use.inp 
/*
test_use.inp
Prototype:
use  [StringConsts](Types#StringConsts) 
*/



``` 

___
## validate:

validate Query = Query
validate NUMBER_CONST = COUNT Query
validate COUNT Query = COUNT Query

validate|DESCBODY
validate Query = Query
validate NUMBER_CONST = COUNT Query
validate COUNT Query = COUNT Query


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

virtual_project|DESCBODY
virtual_project [  [ [AttrList](Types#AttrList) X](Types# [AttrList](Types#AttrList) X)  ] Expr


```Cpp
 //test_virtual_project.inp 
/*
test_virtual_project.inp
Prototype:
virtual_project [  [ [AttrList](Types#AttrList) X](Types# [AttrList](Types#AttrList) X)  ] Expr
*/



``` 

___
## while:

while ID program END

while|DESCBODY
while ID program END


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

while_change|DESCBODY
while_change ID program END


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

words|DESCBODY
words [ NUMBER_CONST ,  [IdList](Types#IdList)  ] [  [IdList](Types#IdList)  ] Expr


```Cpp
 //test_words.inp 
/*
test_words.inp
Prototype:
words [ NUMBER_CONST ,  [IdList](Types#IdList)  ] [  [IdList](Types#IdList)  ] Expr
*/



``` 

___
