## **Table name: actions**

|**COLUMN NAME**|**DATATYPE**|**NOT NULL**|**COMMENTS**|
| :- | :- | :- | :- |
|<p> </p><p>![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  id</p><p> </p>|<p> </p><p>TEXT</p><p> </p>|<p> </p><p>True</p>|<p> </p><p> </p>|
|<p> </p><p>![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  resource\_id</p><p> </p>|<p> </p><p>TEXT</p><p> </p>|<p> </p><p>False</p>|<p> </p><p> </p>|
|<p> </p><p>![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  resource\_type</p><p> </p>|<p> </p><p>TEXT</p><p> </p>|<p> </p><p>True</p>|<p> </p><p> </p>|
|<p> </p><p>![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  actor\_id</p><p> </p>|<p> </p><p>TEXT</p><p> </p>|<p> </p><p>True</p>|<p> </p><p> </p>|
|<p> </p><p>![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  actor\_type</p><p> </p>|<p> </p><p>TEXT</p><p> </p>|<p> </p><p>True</p>|<p> </p><p> </p>|
|<p> </p><p>![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  event</p><p> </p>|<p> </p><p>TEXT</p><p> </p>|<p> </p><p>True</p>|<p> </p><p> </p>|
|<p> </p><p>![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  context</p><p> </p>|<p> </p><p>TEXT</p><p> </p>|<p> </p><p>False</p>|<p> </p><p> </p>|
|<p> </p><p>![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  created\_at</p><p> </p>|<p> </p><p>NUMERIC</p><p> </p>|<p> </p><p>True</p>|<p> </p><p> </p>|


|**PRIMARY KEY NAME**|**COLUMNS**|**COMMENTS**|
| :- | :- | :- |
|<p> </p><p>![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  PK\_actions</p><p> </p>|<p> </p><p>id</p>|<p> </p><p> </p><p> </p>|

## **Table name: api\_keys**

|**COLUMN NAME**|**DATATYPE**|**NOT NULL**|**COMMENTS**|
| :- | :- | :- | :- |
|<p> </p><p>![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  id</p><p> </p>|<p> </p><p>TEXT</p><p> </p>|<p> </p><p>True</p>|<p> </p><p> </p>|
|<p> </p><p>![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  type</p><p> </p>|<p> </p><p>TEXT</p><p> </p>|<p> </p><p>True</p>|<p> </p><p> </p>|
|<p> </p><p>![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  secret</p><p> </p>|<p> </p><p>TEXT</p><p> </p>|<p> </p><p>True</p>|<p> </p><p> </p>|
|<p> </p><p>![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  role\_id</p><p> </p>|<p> </p><p>TEXT</p><p> </p>|<p> </p><p>False</p>|<p> </p><p> </p>|
|<p> </p><p>![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  integration\_id</p><p> </p>|<p> </p><p>TEXT</p><p> </p>|<p> </p><p>False</p>|<p> </p><p> </p>|
|<p> </p><p>![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  user\_id</p><p> </p>|<p> </p><p>TEXT</p><p> </p>|<p> </p><p>False</p>|<p> </p><p> </p>|
|<p> </p><p>![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  last\_seen\_at</p><p> </p>|<p> </p><p>NUMERIC</p><p> </p>|<p> </p><p>False</p>|<p> </p><p> </p>|
|<p> </p><p>![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  last\_seen\_version</p><p> </p>|<p> </p><p>TEXT</p><p> </p>|<p> </p><p>False</p>|<p> </p><p> </p>|
|<p> </p><p>![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  created\_at</p><p> </p>|<p> </p><p>NUMERIC</p><p> </p>|<p> </p><p>True</p>|<p> </p><p> </p>|
|<p> </p><p>![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  created\_by</p><p> </p>|<p> </p><p>TEXT</p><p> </p>|<p> </p><p>True</p>|<p> </p><p> </p>|
|<p> </p><p>![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  updated\_at</p><p> </p>|<p> </p><p>NUMERIC</p><p> </p>|<p> </p><p>False</p>|<p> </p><p> </p>|
|<p> </p><p>![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  updated\_by</p><p> </p>|<p> </p><p>TEXT</p><p> </p>|<p> </p><p>False</p>|<p> </p><p> </p>|


|**PRIMARY KEY NAME**|**COLUMNS**|**COMMENTS**|
| :- | :- | :- |
|<p> </p><p>![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  PK\_api\_keys</p><p> </p>|<p> </p><p>id</p>|<p> </p><p> </p><p> </p>|


|**TYPE / NAME**|**COLUMNS**|**COMMENTS**|
| :- | :- | :- |
|<p> </p><p>![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  «index»  api\_keys\_secret\_unique</p><p> </p>|<p> </p><p>secret</p>|<p> </p><p> </p><p> </p>|

## **Table name: app\_fields**

|**COLUMN NAME**|**DATATYPE**|**NOT NULL**|**COMMENTS**|
| :- | :- | :- | :- |
|<p> </p><p>![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  id</p><p> </p>|<p> </p><p>TEXT</p><p> </p>|<p> </p><p>True</p>|<p> </p><p> </p>|
|<p> </p><p>![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  key</p><p> </p>|<p> </p><p>TEXT</p><p> </p>|<p> </p><p>True</p>|<p> </p><p> </p>|
|<p> </p><p>![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  value</p><p> </p>|<p> </p><p>TEXT</p><p> </p>|<p> </p><p>False</p>|<p> </p><p> </p>|
|<p> </p><p>![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  type</p><p> </p>|<p> </p><p>TEXT</p><p> </p>|<p> </p><p>True</p>|<p> </p><p>Initial value: 'html'</p><p> </p>|
|<p> </p><p>![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  app\_id</p><p> </p>|<p> </p><p>TEXT</p><p> </p>|<p> </p><p>True</p>|<p> </p><p> </p>|
|<p> </p><p>![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  relatable\_id</p><p> </p>|<p> </p><p>TEXT</p><p> </p>|<p> </p><p>True</p>|<p> </p><p> </p>|
|<p> </p><p>![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  relatable\_type</p><p> </p>|<p> </p><p>TEXT</p><p> </p>|<p> </p><p>True</p>|<p> </p><p>Initial value: 'posts'</p><p> </p>|
|<p> </p><p>![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  active</p><p> </p>|<p> </p><p>NUMERIC</p><p> </p>|<p> </p><p>True</p>|<p> </p><p>Initial value: '1'</p><p> </p>|
|<p> </p><p>![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  created\_at</p><p> </p>|<p> </p><p>NUMERIC</p><p> </p>|<p> </p><p>True</p>|<p> </p><p> </p>|
|<p> </p><p>![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  created\_by</p><p> </p>|<p> </p><p>TEXT</p><p> </p>|<p> </p><p>True</p>|<p> </p><p> </p>|
|<p> </p><p>![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  updated\_at</p><p> </p>|<p> </p><p>NUMERIC</p><p> </p>|<p> </p><p>False</p>|<p> </p><p> </p>|
|<p> </p><p>![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  updated\_by</p><p> </p>|<p> </p><p>TEXT</p><p> </p>|<p> </p><p>False</p>|<p> </p><p> </p>|


|**PRIMARY KEY NAME**|**COLUMNS**|**COMMENTS**|
| :- | :- | :- |
|<p> </p><p>![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  PK\_app\_fields</p><p> </p>|<p> </p><p>id</p>|<p> </p><p> </p><p> </p>|


|**FOREIGN KEY NAME**|**COLUMNS**|**REFERENCES**|
| :- | :- | :- |
|<p> </p><p>![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  FK\_app\_fields\_apps</p>|<p> </p><p>app\_id</p><p> </p>|<p> </p><p>apps(id)</p><p> </p>|