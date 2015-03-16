### ACondition:

 desc 

```Cpp
ACondition :  NSimpleCondition 
| ACondition AND NSimpleCondition
```


### ALIAS_ID:

 desc 

```Cpp
ALIAS_ID :  ID
```


### AttrList:

 desc 

```Cpp
AttrList :  ID_F 
| AttrList , ID_F
```


### AttrList2:

 desc 

```Cpp
AttrList2 :  ID_F 
|( FieldList ) = ID ( ExpList )
|( FieldList ) = ID ( )
| AttrListEx
|ID_F = ID
| AttrList2 , ID_F 
| AttrList2 , FieldDef = expression
| AttrList2 , ( FieldList ) = ID ( ExpList )
| AttrList2 , ( FieldList ) = ID ( )
| AttrList2 , ID_F = ID 
| AttrList2 , AttrListEx
```


### AttrList3:

 desc 

```Cpp
AttrList3 :  ( AttrList ) = ID ( ExpList )
| ( AttrList ) = ID ( )
| AttrList3 , ( AttrList ) = ID ( ExpList ) 
| AttrList3 , ( AttrList ) = ID ( )
```


### AttrList4:

 desc 

```Cpp
AttrList4 :  ID_F 
| FieldDef 
| FieldDef = expression 
| AttrList4 , ID_F 
| AttrList4 , FieldDef 
| AttrList4 , FieldDef = expression
```


### AttrList4List:

 desc 

```Cpp
AttrList4List :  ID AS_FILE ID_T ( AttrList4 )
| AttrList4List , ID AS_FILE ID_T( AttrList4 )
```


### AttrListEx:

 desc 

```Cpp
AttrListEx :  ALL_EXCEPT [ AttrListR ]
| ALL_EXCEPT [ ] 
| AS_FILE [ ID_T ]
| STRING_CONST
```


### AttrListR:

 desc 

```Cpp
AttrListR :  ID_F 
| STRING_CONST
| AttrList , ID_F 
| AttrList , STRING_CONST
```


### AttrListX:

 desc 

```Cpp
AttrListX : ID_F
| ALL_EXCEPT [ AttrListR ]
| AttrListX , ID_F
```


### BinaryExpr:

 desc 

```Cpp
BinaryExpr :  SJoin Hash_buckets SDIFF Expr
| SJoin Hash_buckets INTERSECT Expr
| SJoin Hash_buckets MINUS Expr
| SJoin Hash_buckets TSELECT Expr
| Expr UNION Expr
| Expr UNION2 Expr
| SJoin Hash_buckets JOIN MaxCombSJoin
| SJoin Hash_buckets JOIN [ IdList ]MaxCombSJoin
| SJoin LOCAL_JOIN MaxCombSJoin
| SJoin LOCAL_JOIN [ IdList ]MaxCombSJoin
| SJoin LOCAL_JOIN_NO_SORT MaxCombSJoin
| SJoin LOCAL_JOIN_NO_SORT [ IdList ]MaxCombSJoin
| SJoin Hash_buckets PARALLEL JOIN MaxCombSJoin 
| SJoin Hash_buckets PARALLEL JOIN [ IdList ] MaxCombSJoin 
| SJoin Hash_buckets PARALLEL ID ID JOIN [ IdList ] MaxComb SJoin 
| SJoin Hash_buckets PARALLEL ID ID JOIN MaxCombSJoin
```


### BlobBody:

 desc 

```Cpp
BlobBody :  [ IdList ] [ NUMBER_CONST ] ( QueryList )
```


### Condition:

 desc 

```Cpp
Condition :  ACondition 
|Condition OR ACondition
```


### DefaultValues:

 desc 

```Cpp
DefaultValues :  ID_F = expression
| DefaultValues , ID_F = expression
```


### ExpList:

 desc 

```Cpp
ExpList :  expression 
| ExpList , expression
```


### ExpList:

 desc 

```Cpp
ExpList :  expression 
| ExpList , expression
```


### FieldDef:

 desc 

```Cpp
FieldDef :  FieldDef0 
| FieldDef0 JSon
```


### FieldDef0:

 desc 

```Cpp
FieldDef0 :  ID ID 
| ID ID : NUMBER_CONST
| ID ID [ NUMBER_CONST ]
```


### FieldList:

 desc 

```Cpp
FieldList :  FieldDef
| FieldList , FieldDef
```


### Hash_buckets:

 desc 

```Cpp
Hash_buckets :  
| HASH [ NUMBER_CONST ]
| HASH
```


### ID_F:

 desc 

```Cpp
ID_F :  ID
| FIELD_COLON NUMBER_CONST 
| FIELD_COLON NUMBER_CONST : ALIAS_ID
```


### ID_L:

 desc 

```Cpp
ID_L :  ID
```


### ID_T:

 desc 

```Cpp
ID_T :  ID
```


### IdList:

 desc 

```Cpp
IdList :  ID_F
|IdList , ID_F
```


### IdListA:

 desc 

```Cpp
IdListA :  ALIAS_ID
|IdListA , ALIAS_ID
```


### IdListPlus:

 desc 

```Cpp
IdListPlus :  ID_F
|AttrListEx
|IdListPlus , ID_F
| IdListPlus , AttrListEx
```


### IdListS:

 desc 

```Cpp
IdListS :  ID_F
| - ID_F
|IdListS , ID_F
|IdListS , - ID_F
```


### IdListSEx:

 desc 

```Cpp
IdListSEx :  ID_F
| - ID_F
|AttrListEx
|IdListSEx , ID_F
| IdListSEx , AttrListEx
|IdListSEx , - ID_F
```


### InitalizeFile:

 desc 

```Cpp
InitalizeFile :  _GENERATE NUMBER_CONST 
| INITIALIZE [ Values]
| INITIALIZE_ALL [ Values]
|
```


### JSon:

 desc 

```Cpp
JSon :  { JSonO }
```


### JSonL:

 desc 

```Cpp
JSonL :  JSonValue
| JSonL , JSonValue
```


### JSonO:

 desc 

```Cpp
JSonO :  STRING_CONST : JSonValue 
| JSonO , STRING_CONST :JSonValue
```


### JSonValue:

 desc 

```Cpp
JSonValue :  NUMBER_CONST 
| STRING_CONST 
| FLOAT_CONST
| { JSonO}
| [ JSonL ]
```


### MACRO_EOFF:

 desc 

```Cpp
MACRO_EOFF :  MACRO
```


### MEOff:

 desc 

```Cpp
MEOff :  (
```


### MEOn:

 desc 

```Cpp
MEOn :  )
```


### MaxComb:

 desc 

```Cpp
MaxComb : 
|MAX_COMBINATIONS [ NUMBER_CONST ]
```


### NOper:

 desc 

```Cpp
NOper :  Operand 
| - NOper
```


### NSimpleCondition:

 desc 

```Cpp
NSimpleCondition :  SimpleCondition 
|NOT SimpleCondition
```


### NT_ID:

 desc 

```Cpp
NT_ID :  ID_F
```


### NamedQuery:

 desc 

```Cpp
NamedQuery :  STRING_CONST Query
| Query
| REQUIRED STRING_CONST Query
| REQUIRED Query
| SINGLE STRING_CONST Query
| SINGLE Query
| SINGLE REQUIRED STRING_CONST Query
| SINGLE REQUIRED Query
```


### NodeRanges:

 desc 

```Cpp
NodeRanges : 
| [ NUMBER_CONST : NUMBER_CONST , NUMBER_CONST : NUMBER_CONST ]
```


### Operand:

 desc 

```Cpp
Operand :  ID_F 
| STRING_CONST 
| NUMBER_CONST
|FLOAT_CONST
| ( expression ) 
| TypeDef ID ( ExpList )
```


### OptIdList:

 desc 

```Cpp
OptIdList :  IdList 
|
```


### OptStringConsts:

 desc 

```Cpp
OptStringConsts :  
| STRING_CONST
| STRING_CONST STRING_CONST
```


### QueryList:

 desc 

```Cpp
QueryList :  NamedQuery
| QueryList , NamedQuery
```


### RValue:

 desc 

```Cpp
RValue :  ( Operand
| RValue , Operand
```


### Relop:

 desc 

```Cpp
Relop :  < 
| LE 
| = 
| NE 
|> 
| GE
```


### RenameList:

 desc 

```Cpp
RenameList :  ID_F / ID_F
| ID_F = ID_F
| ALL_EXCEPT [ AttrListR ] STRING_CONST
| ALL_EXCEPT [ ] STRING_CONST
| STRING_CONST = STRING_CONST
| RenameList , ID_F / ID_F
| RenameList , ID_F = ID_F
| RenameList , ALL_EXCEPT [ AttrListR ] STRING_CONST
| RenameList , ALL_EXCEPT [ ] STRING_CONST
| RenameList , STRING_CONST = STRING_CONST
```


### SJoin:

 desc 

```Cpp
SJoin : Expr 
| ( DefaultValues )Expr 
| SPLIT ID OptStringConsts Expr
```


### SNC:

 desc 

```Cpp
SNC :  NUMBER_CONST 
| - SNC
```


### SafeOrKeep:

 desc 

```Cpp
SafeOrKeep :  
| KEEP 
| SAFE
```


### SimpleCondition:

 desc 

```Cpp
SimpleCondition :  expression Relop expression 
|ID_F IN STRING_CONST
| ( Condition ) 
| EDIT_DIST ( NT_ID , NT_ID ) = NUMBER_CONST
| EDIT_DIST ( NT_ID , NT_ID ) = NUMBER_CONST - NUMBER_CONST
|ID ( ExpList )
```


### Split:

 desc 

```Cpp
Split :  SplitCond 
| Split SplitCond
```


### SplitCond:

 desc 

```Cpp
SplitCond :  SPLIT ALIAS_ID OptStringConsts [ Condition ]
```


### StringConsts:

 desc 

```Cpp
StringConsts :  STRING_CONST 
| StringConsts , STRING_CONST
```


### StringConsts_ID:

 desc 

```Cpp
StringConsts_ID :  STRING_CONST
| ID_L
| StringConsts_ID , STRING_CONST
| StringConsts_ID , ID_L
```


### TypeDef:

 desc 

```Cpp
TypeDef :  ID
| ID [ NUMBER_CONST ]
```


### Values:

 desc 

```Cpp
Values :  RValue )
| Values , RValue )
```


### _Expr:

 desc 

```Cpp
_Expr :  Expr
```


### expression:

 desc 

```Cpp
expression :  pexp
| expression + pexp
| expression - pexp
```


### pexp:

 desc 

```Cpp
pexp :  NOper
| pexp * NOper 
| pexp / NOper
```



