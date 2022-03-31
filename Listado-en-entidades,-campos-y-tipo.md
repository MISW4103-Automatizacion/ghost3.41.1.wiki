## **Nombre tabla: actions**

|**Nombre columna**|**Tipo Dato**|**NOT NULL**|**Comentario**|
| :- | :- | :- | :- |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  id|TEXT|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  resource\_id|TEXT|False| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  resource\_type|TEXT|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  actor\_id|TEXT|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  actor\_type|TEXT|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  event|TEXT|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  context|TEXT|False| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  created\_at|NUMERIC|True| |


|**PRIMARY KEY NAME**|**COLUMNS**|**Comentario**|
| :- | :- | :- |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  PK\_actions|id| |





## **Nombre tabla: api\_keys**

|**Nombre columna**|**Tipo Dato**|**NOT NULL**|**Comentario**|
| :- | :- | :- | :- |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  id|TEXT|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  type|TEXT|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  secret|TEXT|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  role\_id|TEXT|False| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  integration\_id|TEXT|False| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  user\_id|TEXT|False| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  last\_seen\_at|NUMERIC|False| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  last\_seen\_version|TEXT|False| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  created\_at|NUMERIC|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  created\_by|TEXT|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  updated\_at|NUMERIC|False| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  updated\_by|TEXT|False| |


|**PRIMARY KEY NAME**|**COLUMNS**|**Comentario**|
| :- | :- | :- |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  PK\_api\_keys|id| |


|**TYPE / NAME**|**COLUMNS**|**Comentario**|
| :- | :- | :- |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  «index»  api\_keys\_secret\_unique|secret| |





## **Nombre tabla: app\_fields**

|**Nombre columna**|**Tipo Dato**|**NOT NULL**|**Comentario**|
| :- | :- | :- | :- |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  id|TEXT|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  key|TEXT|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  value|TEXT|False| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  type|TEXT|True|Initial value: 'html'|
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  app\_id|TEXT|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  relatable\_id|TEXT|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  relatable\_type|TEXT|True|Initial value: 'posts'|
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  active|NUMERIC|True|Initial value: '1'|
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  created\_at|NUMERIC|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  created\_by|TEXT|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  updated\_at|NUMERIC|False| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  updated\_by|TEXT|False| |


|**PRIMARY KEY NAME**|**COLUMNS**|**Comentario**|
| :- | :- | :- |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  PK\_app\_fields|id| |


|**FOREIGN KEY NAME**|**COLUMNS**|**REFERENCES**|
| :- | :- | :- |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  FK\_app\_fields\_apps|app\_id|apps(id)|





## **Nombre tabla: app\_settings**

|**Nombre columna**|**Tipo Dato**|**NOT NULL**|**Comentario**|
| :- | :- | :- | :- |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  id|TEXT|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  key|TEXT|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  value|TEXT|False| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  app\_id|TEXT|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  created\_at|NUMERIC|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  created\_by|TEXT|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  updated\_at|NUMERIC|False| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  updated\_by|TEXT|False| |


|**PRIMARY KEY NAME**|**COLUMNS**|**Comentario**|
| :- | :- | :- |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  PK\_app\_settings|id| |


|**TYPE / NAME**|**COLUMNS**|**Comentario**|
| :- | :- | :- |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  «index»  app\_settings\_key\_unique|key| |


|**FOREIGN KEY NAME**|**COLUMNS**|**REFERENCES**|
| :- | :- | :- |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  FK\_app\_settings\_apps|app\_id|apps(id)|





## **Nombre tabla: apps**

|**Nombre columna**|**Tipo Dato**|**NOT NULL**|**Comentario**|
| :- | :- | :- | :- |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  id|TEXT|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  name|TEXT|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  slug|TEXT|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  version|TEXT|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  status|TEXT|True|Initial value: 'inactive'|
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  created\_at|NUMERIC|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  created\_by|TEXT|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  updated\_at|NUMERIC|False| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  updated\_by|TEXT|False| |


|**PRIMARY KEY NAME**|**COLUMNS**|**Comentario**|
| :- | :- | :- |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  PK\_apps|id| |


|**TYPE / NAME**|**COLUMNS**|**Comentario**|
| :- | :- | :- |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  «index»  apps\_slug\_unique|slug| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  «index»  apps\_name\_unique|name| |


## **Nombre tabla: brute**

|**Nombre columna**|**Tipo Dato**|**NOT NULL**|**Comentario**|
| :- | :- | :- | :- |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  key|TEXT|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  firstRequest|INTEGER|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  lastRequest|INTEGER|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  lifetime|INTEGER|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  count|INTEGER|True| |


## **Nombre tabla: email\_batches**

|**Nombre columna**|**Tipo Dato**|**NOT NULL**|**Comentario**|
| :- | :- | :- | :- |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  id|TEXT|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  email\_id|TEXT|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  provider\_id|TEXT|False| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  status|TEXT|True|Initial value: 'pending'|
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  created\_at|NUMERIC|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  updated\_at|NUMERIC|True| |


|**PRIMARY KEY NAME**|**COLUMNS**|**Comentario**|
| :- | :- | :- |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  PK\_email\_batches|id| |


|**FOREIGN KEY NAME**|**COLUMNS**|**REFERENCES**|
| :- | :- | :- |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  FK\_email\_batches\_emails|email\_id|emails(id)|


## **Nombre tabla: email\_recipients**

|**Nombre columna**|**Tipo Dato**|**NOT NULL**|**Comentario**|
| :- | :- | :- | :- |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  id|TEXT|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  email\_id|TEXT|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  member\_id|TEXT|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  batch\_id|TEXT|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  processed\_at|NUMERIC|False| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  delivered\_at|NUMERIC|False| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  opened\_at|NUMERIC|False| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  failed\_at|NUMERIC|False| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  member\_uuid|TEXT|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  member\_email|TEXT|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  member\_name|TEXT|False| |


|**PRIMARY KEY NAME**|**COLUMNS**|**Comentario**|
| :- | :- | :- |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  PK\_email\_recipients|id| |


|**TYPE / NAME**|**COLUMNS**|**Comentario**|
| :- | :- | :- |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  «index»  email\_recipients\_email\_id\_member\_email\_index|email\_id, member\_email| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  «index»  email\_recipients\_failed\_at\_index|failed\_at| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  «index»  email\_recipients\_opened\_at\_index|opened\_at| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  «index»  email\_recipients\_delivered\_at\_index|delivered\_at| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  «index»  email\_recipients\_member\_id\_index|member\_id| |


|**FOREIGN KEY NAME**|**COLUMNS**|**REFERENCES**|
| :- | :- | :- |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  FK\_email\_recipients\_emails|email\_id|emails(id)|
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  FK\_email\_recipients\_email\_batches|batch\_id|email\_batches(id)|





## **Nombre tabla: emails**

|**Nombre columna**|**Tipo Dato**|**NOT NULL**|**Comentario**|
| :- | :- | :- | :- |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  id|TEXT|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  post\_id|TEXT|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  uuid|TEXT|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  status|TEXT|True|Initial value: 'pending'|
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  recipient\_filter|TEXT|True|Initial value: 'paid'|
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  error|TEXT|False| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  error\_data|TEXT|False| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  email\_count|INTEGER|True|Initial value: '0'|
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  delivered\_count|INTEGER|True|Initial value: '0'|
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  opened\_count|INTEGER|True|Initial value: '0'|
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  failed\_count|INTEGER|True|Initial value: '0'|
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  subject|TEXT|False| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  from|TEXT|False| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  reply\_to|TEXT|False| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  html|TEXT|False| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  plaintext|TEXT|False| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  track\_opens|NUMERIC|True|Initial value: '0'|
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  submitted\_at|NUMERIC|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  created\_at|NUMERIC|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  created\_by|TEXT|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  updated\_at|NUMERIC|False| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  updated\_by|TEXT|False| |


|**PRIMARY KEY NAME**|**COLUMNS**|**Comentario**|
| :- | :- | :- |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  PK\_emails|id| |


|**TYPE / NAME**|**COLUMNS**|**Comentario**|
| :- | :- | :- |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  «index»  emails\_post\_id\_index|post\_id| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  «index»  emails\_post\_id\_unique|post\_id| |

## **Nombre tabla: integrations**

|**Nombre columna**|**Tipo Dato**|**NOT NULL**|**Comentario**|
| :- | :- | :- | :- |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  id|TEXT|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  type|TEXT|True|Initial value: 'custom'|
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  name|TEXT|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  slug|TEXT|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  icon\_image|TEXT|False| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  description|TEXT|False| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  created\_at|NUMERIC|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  created\_by|TEXT|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  updated\_at|NUMERIC|False| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  updated\_by|TEXT|False| |


|**PRIMARY KEY NAME**|**COLUMNS**|**Comentario**|
| :- | :- | :- |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  PK\_integrations|id| |


|**TYPE / NAME**|**COLUMNS**|**Comentario**|
| :- | :- | :- |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  «index»  integrations\_slug\_unique|slug| |

## **Nombre tabla: invites**

|**Nombre columna**|**Tipo Dato**|**NOT NULL**|**Comentario**|
| :- | :- | :- | :- |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  id|TEXT|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  role\_id|TEXT|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  status|TEXT|True|Initial value: 'pending'|
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  token|TEXT|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  email|TEXT|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  expires|INTEGER|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  created\_at|NUMERIC|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  created\_by|TEXT|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  updated\_at|NUMERIC|False| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  updated\_by|TEXT|False| |


|**PRIMARY KEY NAME**|**COLUMNS**|**Comentario**|
| :- | :- | :- |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  PK\_invites|id| |


|**TYPE / NAME**|**COLUMNS**|**Comentario**|
| :- | :- | :- |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  «index»  invites\_email\_unique|email| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  «index»  invites\_token\_unique|token| |


## **Nombre tabla: labels**


|**Nombre columna**|**Tipo Dato**|**NOT NULL**|**Comentario**|
| :- | :- | :- | :- |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  id|TEXT|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  name|TEXT|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  slug|TEXT|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  created\_at|NUMERIC|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  created\_by|TEXT|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  updated\_at|NUMERIC|False| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  updated\_by|TEXT|False| |


|**PRIMARY KEY NAME**|**COLUMNS**|**Comentario**|
| :- | :- | :- |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  PK\_labels|id| |


|**TYPE / NAME**|**COLUMNS**|**Comentario**|
| :- | :- | :- |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  «index»  labels\_slug\_unique|slug| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  «index»  labels\_name\_unique|name| |



## **Nombre tabla: members**


|**Nombre columna**|**Tipo Dato**|**NOT NULL**|**Comentario**|
| :- | :- | :- | :- |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  id|TEXT|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  uuid|TEXT|False| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  email|TEXT|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  name|TEXT|False| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  note|TEXT|False| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  geolocation|TEXT|False| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  subscribed|NUMERIC|False|Initial value: '1'|
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  email\_count|INTEGER|True|Initial value: '0'|
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  email\_opened\_count|INTEGER|True|Initial value: '0'|
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  email\_open\_rate|INTEGER|False| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  created\_at|NUMERIC|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  created\_by|TEXT|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  updated\_at|NUMERIC|False| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  updated\_by|TEXT|False| |


|**PRIMARY KEY NAME**|**COLUMNS**|**Comentario**|
| :- | :- | :- |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  PK\_members|id| |


|**TYPE / NAME**|**COLUMNS**|**Comentario**|
| :- | :- | :- |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  «index»  members\_email\_open\_rate\_index|email\_open\_rate| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  «index»  members\_email\_unique|email| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  «index»  members\_uuid\_unique|uuid| |


## **Nombre tabla: members\_labels**


|**Nombre columna**|**Tipo Dato**|**NOT NULL**|**Comentario**|
| :- | :- | :- | :- |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  id|TEXT|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  member\_id|TEXT|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  label\_id|TEXT|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  sort\_order|INTEGER|True|Initial value: '0'|


|**PRIMARY KEY NAME**|**COLUMNS**|**Comentario**|
| :- | :- | :- |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  PK\_members\_labels|id| |


|**FOREIGN KEY NAME**|**COLUMNS**|**REFERENCES**|
| :- | :- | :- |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  FK\_members\_labels\_labels|label\_id|labels(id)|
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  FK\_members\_labels\_members|member\_id|members(id)|


## **Nombre tabla: members\_stripe\_customers**


|**Nombre columna**|**Tipo Dato**|**NOT NULL**|**Comentario**|
| :- | :- | :- | :- |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  id|TEXT|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  member\_id|TEXT|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  customer\_id|TEXT|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  name|TEXT|False| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  email|TEXT|False| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  created\_at|NUMERIC|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  created\_by|TEXT|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  updated\_at|NUMERIC|False| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  updated\_by|TEXT|False| |


|**PRIMARY KEY NAME**|**COLUMNS**|**Comentario**|
| :- | :- | :- |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  PK\_members\_stripe\_customers|id| |


|**TYPE / NAME**|**COLUMNS**|**Comentario**|
| :- | :- | :- |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  «index»  members\_stripe\_customers\_customer\_id\_unique|customer\_id| |


|**FOREIGN KEY NAME**|**COLUMNS**|**REFERENCES**|
| :- | :- | :- |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  FK\_members\_stripe\_customers\_members|member\_id|members(id)|



## **Nombre tabla: members\_stripe\_customers\_subscriptions**


|**Nombre columna**|**Tipo Dato**|**NOT NULL**|**Comentario**|
| :- | :- | :- | :- |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  id|TEXT|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  customer\_id|TEXT|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  subscription\_id|TEXT|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  plan\_id|TEXT|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  status|TEXT|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  cancel\_at\_period\_end|NUMERIC|True|Initial value: '0'|
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  cancellation\_reason|TEXT|False| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  current\_period\_end|NUMERIC|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  start\_date|NUMERIC|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  default\_payment\_card\_last4|TEXT|False| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  created\_at|NUMERIC|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  created\_by|TEXT|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  updated\_at|NUMERIC|False| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  updated\_by|TEXT|False| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  plan\_nickname|TEXT|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  plan\_interval|TEXT|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  plan\_amount|INTEGER|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  plan\_currency|TEXT|True| |


|**PRIMARY KEY NAME**|**COLUMNS**|**Comentario**|
| :- | :- | :- |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  PK\_members\_stripe\_customers\_subscriptions|id| |


|**TYPE / NAME**|**COLUMNS**|**Comentario**|
| :- | :- | :- |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  «index»  members\_stripe\_customers\_subscriptions\_subscription\_id\_unique|subscription\_id| |


|**FOREIGN KEY NAME**|**COLUMNS**|**REFERENCES**|
| :- | :- | :- |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  FK\_members\_stripe\_customers\_subscriptions\_membe...|customer\_id|members\_stripe\_customers(customer\_id)|





## **Nombre tabla: migrations**


|**Nombre columna**|**Tipo Dato**|**NOT NULL**|**Comentario**|
| :- | :- | :- | :- |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  id|INTEGER|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  name|TEXT|False| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  version|TEXT|False| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  currentVersion|TEXT|False| |


|**PRIMARY KEY NAME**|**COLUMNS**|**Comentario**|
| :- | :- | :- |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  PK\_migrations|id| |


|**TYPE / NAME**|**COLUMNS**|**Comentario**|
| :- | :- | :- |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  «index»  migrations\_name\_version\_unique|name, version| |





## **Nombre tabla: migrations\_lock**


|**Nombre columna**|**Tipo Dato**|**NOT NULL**|**Comentario**|
| :- | :- | :- | :- |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  lock\_key|TEXT|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  locked|NUMERIC|False|Initial value: '0'|
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  acquired\_at|NUMERIC|False| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  released\_at|NUMERIC|False| |


|**TYPE / NAME**|**COLUMNS**|**Comentario**|
| :- | :- | :- |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  «index»  migrations\_lock\_lock\_key\_unique|lock\_key| |


## **Nombre tabla: mobiledoc\_revisions**


|**Nombre columna**|**Tipo Dato**|**NOT NULL**|**Comentario**|
| :- | :- | :- | :- |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  id|TEXT|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  post\_id|TEXT|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  mobiledoc|TEXT|False| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  created\_at\_ts|INTEGER|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  created\_at|NUMERIC|True| |


|**PRIMARY KEY NAME**|**COLUMNS**|**Comentario**|
| :- | :- | :- |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  PK\_mobiledoc\_revisions|id| |


|**TYPE / NAME**|**COLUMNS**|**Comentario**|
| :- | :- | :- |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  «index»  mobiledoc\_revisions\_post\_id\_index|post\_id| |


## **Nombre tabla: permissions**


|**Nombre columna**|**Tipo Dato**|**NOT NULL**|**Comentario**|
| :- | :- | :- | :- |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  id|TEXT|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  name|TEXT|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  object\_type|TEXT|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  action\_type|TEXT|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  object\_id|TEXT|False| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  created\_at|NUMERIC|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  created\_by|TEXT|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  updated\_at|NUMERIC|False| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  updated\_by|TEXT|False| |


|**PRIMARY KEY NAME**|**COLUMNS**|**Comentario**|
| :- | :- | :- |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  PK\_permissions|id| |


|**TYPE / NAME**|**COLUMNS**|**Comentario**|
| :- | :- | :- |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  «index»  permissions\_name\_unique|name| |


## **Nombre tabla: permissions\_apps**


|**Nombre columna**|**Tipo Dato**|**NOT NULL**|**Comentario**|
| :- | :- | :- | :- |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  id|TEXT|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  app\_id|TEXT|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  permission\_id|TEXT|True| |


|**PRIMARY KEY NAME**|**COLUMNS**|**Comentario**|
| :- | :- | :- |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  PK\_permissions\_apps|id| |





## **Nombre tabla: permissions\_roles**


|**Nombre columna**|**Tipo Dato**|**NOT NULL**|**Comentario**|
| :- | :- | :- | :- |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  id|TEXT|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  role\_id|TEXT|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  permission\_id|TEXT|True| |


|**PRIMARY KEY NAME**|**COLUMNS**|**Comentario**|
| :- | :- | :- |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  PK\_permissions\_roles|id| |





## **Nombre tabla: permissions\_users**



|**Nombre columna**|**Tipo Dato**|**NOT NULL**|**Comentario**|
| :- | :- | :- | :- |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  id|TEXT|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  user\_id|TEXT|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  permission\_id|TEXT|True| |


|**PRIMARY KEY NAME**|**COLUMNS**|**Comentario**|
| :- | :- | :- |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  PK\_permissions\_users|id| |



## **Nombre tabla: posts**


|**Nombre columna**|**Tipo Dato**|**NOT NULL**|**Comentario**|
| :- | :- | :- | :- |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  id|TEXT|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  uuid|TEXT|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  title|TEXT|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  slug|TEXT|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  mobiledoc|TEXT|False| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  html|TEXT|False| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  comment\_id|TEXT|False| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  plaintext|TEXT|False| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  feature\_image|TEXT|False| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  featured|NUMERIC|True|Initial value: '0'|
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  type|TEXT|True|Initial value: 'post'|
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  status|TEXT|True|Initial value: 'draft'|
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  locale|TEXT|False| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  visibility|TEXT|True|Initial value: 'public'|
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  email\_recipient\_filter|TEXT|True|Initial value: 'none'|
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  author\_id|TEXT|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  created\_at|NUMERIC|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  created\_by|TEXT|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  updated\_at|NUMERIC|False| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  updated\_by|TEXT|False| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  published\_at|NUMERIC|False| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  published\_by|TEXT|False| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  custom\_excerpt|TEXT|False| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  codeinjection\_head|TEXT|False| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  codeinjection\_foot|TEXT|False| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  custom\_template|TEXT|False| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  canonical\_url|TEXT|False| |


|**PRIMARY KEY NAME**|**COLUMNS**|**Comentario**|
| :- | :- | :- |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  PK\_posts|id| |


|**TYPE / NAME**|**COLUMNS**|**Comentario**|
| :- | :- | :- |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  «index»  posts\_slug\_unique|slug| |



## **Nombre tabla: posts\_authors**

|**Nombre columna**|**Tipo Dato**|**NOT NULL**|**Comentario**|
| :- | :- | :- | :- |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  id|TEXT|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  post\_id|TEXT|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  author\_id|TEXT|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  sort\_order|INTEGER|True|Initial value: '0'|


|**PRIMARY KEY NAME**|**COLUMNS**|**Comentario**|
| :- | :- | :- |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  PK\_posts\_authors|id| |


|**FOREIGN KEY NAME**|**COLUMNS**|**REFERENCES**|
| :- | :- | :- |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  FK\_posts\_authors\_posts|post\_id|posts(id)|
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  FK\_posts\_authors\_users|author\_id|users(id)|





## **Nombre tabla: posts\_meta**


|**Nombre columna**|**Tipo Dato**|**NOT NULL**|**Comentario**|
| :- | :- | :- | :- |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  id|TEXT|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  post\_id|TEXT|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  og\_image|TEXT|False| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  og\_title|TEXT|False| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  og\_description|TEXT|False| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  twitter\_image|TEXT|False| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  twitter\_title|TEXT|False| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  twitter\_description|TEXT|False| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  meta\_title|TEXT|False| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  meta\_description|TEXT|False| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  email\_subject|TEXT|False| |


|**PRIMARY KEY NAME**|**COLUMNS**|**Comentario**|
| :- | :- | :- |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  PK\_posts\_meta|id| |


|**TYPE / NAME**|**COLUMNS**|**Comentario**|
| :- | :- | :- |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  «index»  posts\_meta\_post\_id\_unique|post\_id| |


|**FOREIGN KEY NAME**|**COLUMNS**|**REFERENCES**|
| :- | :- | :- |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  FK\_posts\_meta\_posts|post\_id|posts(id)|





## **Nombre tabla: posts\_tags**


|**Nombre columna**|**Tipo Dato**|**NOT NULL**|**Comentario**|
| :- | :- | :- | :- |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  id|TEXT|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  post\_id|TEXT|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  tag\_id|TEXT|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  sort\_order|INTEGER|True|Initial value: '0'|


|**PRIMARY KEY NAME**|**COLUMNS**|**Comentario**|
| :- | :- | :- |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  PK\_posts\_tags|id| |


|**FOREIGN KEY NAME**|**COLUMNS**|**REFERENCES**|
| :- | :- | :- |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  FK\_posts\_tags\_posts|post\_id|posts(id)|
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  FK\_posts\_tags\_tags|tag\_id|tags(id)|





## **Nombre tabla: roles**


|**Nombre columna**|**Tipo Dato**|**NOT NULL**|**Comentario**|
| :- | :- | :- | :- |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  id|TEXT|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  name|TEXT|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  description|TEXT|False| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  created\_at|NUMERIC|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  created\_by|TEXT|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  updated\_at|NUMERIC|False| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  updated\_by|TEXT|False| |


|**PRIMARY KEY NAME**|**COLUMNS**|**Comentario**|
| :- | :- | :- |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  PK\_roles|id| |


|**TYPE / NAME**|**COLUMNS**|**Comentario**|
| :- | :- | :- |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  «index»  roles\_name\_unique|name| |

## **Nombre tabla: roles\_users**


|**Nombre columna**|**Tipo Dato**|**NOT NULL**|**Comentario**|
| :- | :- | :- | :- |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  id|TEXT|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  role\_id|TEXT|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  user\_id|TEXT|True| |


|**PRIMARY KEY NAME**|**COLUMNS**|**Comentario**|
| :- | :- | :- |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  PK\_roles\_users|id| |



## **Nombre tabla: sessions**


|**Nombre columna**|**Tipo Dato**|**NOT NULL**|**Comentario**|
| :- | :- | :- | :- |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  id|TEXT|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  session\_id|TEXT|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  user\_id|TEXT|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  session\_data|TEXT|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  created\_at|NUMERIC|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  updated\_at|NUMERIC|False| |


|**PRIMARY KEY NAME**|**COLUMNS**|**Comentario**|
| :- | :- | :- |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  PK\_sessions|id| |


|**TYPE / NAME**|**COLUMNS**|**Comentario**|
| :- | :- | :- |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  «index»  sessions\_session\_id\_unique|session\_id| |


## **Nombre tabla: settings**


|**Nombre columna**|**Tipo Dato**|**NOT NULL**|**Comentario**|
| :- | :- | :- | :- |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  id|TEXT|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  group|TEXT|True|Initial value: 'core'|
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  key|TEXT|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  value|TEXT|False| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  type|TEXT|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  flags|TEXT|False| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  created\_at|NUMERIC|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  created\_by|TEXT|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  updated\_at|NUMERIC|False| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  updated\_by|TEXT|False| |


|**PRIMARY KEY NAME**|**COLUMNS**|**Comentario**|
| :- | :- | :- |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  PK\_settings|id| |


|**TYPE / NAME**|**COLUMNS**|**Comentario**|
| :- | :- | :- |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  «index»  settings\_key\_unique|key| |



## **Nombre tabla: snippets**


|**Nombre columna**|**Tipo Dato**|**NOT NULL**|**Comentario**|
| :- | :- | :- | :- |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  id|TEXT|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  name|TEXT|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  mobiledoc|TEXT|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  created\_at|NUMERIC|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  created\_by|TEXT|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  updated\_at|NUMERIC|False| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  updated\_by|TEXT|False| |


|**PRIMARY KEY NAME**|**COLUMNS**|**Comentario**|
| :- | :- | :- |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  PK\_snippets|id| |


|**TYPE / NAME**|**COLUMNS**|**Comentario**|
| :- | :- | :- |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  «index»  snippets\_name\_unique|name| |


## **Nombre tabla: tags**


|**Nombre columna**|**Tipo Dato**|**NOT NULL**|**Comentario**|
| :- | :- | :- | :- |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  id|TEXT|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  name|TEXT|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  slug|TEXT|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  description|TEXT|False| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  feature\_image|TEXT|False| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  parent\_id|TEXT|False| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  visibility|TEXT|True|Initial value: 'public'|
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  og\_image|TEXT|False| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  og\_title|TEXT|False| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  og\_description|TEXT|False| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  twitter\_image|TEXT|False| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  twitter\_title|TEXT|False| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  twitter\_description|TEXT|False| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  meta\_title|TEXT|False| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  meta\_description|TEXT|False| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  codeinjection\_head|TEXT|False| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  codeinjection\_foot|TEXT|False| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  canonical\_url|TEXT|False| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  accent\_color|TEXT|False| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  created\_at|NUMERIC|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  created\_by|TEXT|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  updated\_at|NUMERIC|False| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  updated\_by|TEXT|False| |


|**PRIMARY KEY NAME**|**COLUMNS**|**Comentario**|
| :- | :- | :- |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  PK\_tags|id| |


|**TYPE / NAME**|**COLUMNS**|**Comentario**|
| :- | :- | :- |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  «index»  tags\_slug\_unique|slug| |


## **Nombre tabla: tokens**


|**Nombre columna**|**Tipo Dato**|**NOT NULL**|**Comentario**|
| :- | :- | :- | :- |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  id|TEXT|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  token|TEXT|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  data|TEXT|False| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  created\_at|NUMERIC|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  created\_by|TEXT|True| |


|**PRIMARY KEY NAME**|**COLUMNS**|**Comentario**|
| :- | :- | :- |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  PK\_tokens|id| |


|**TYPE / NAME**|**COLUMNS**|**Comentario**|
| :- | :- | :- |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  «index»  tokens\_token\_index|token| |


## **Nombre tabla: users**


|**Nombre columna**|**Tipo Dato**|**NOT NULL**|**Comentario**|
| :- | :- | :- | :- |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  id|TEXT|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  name|TEXT|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  slug|TEXT|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  password|TEXT|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  email|TEXT|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  profile\_image|TEXT|False| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  cover\_image|TEXT|False| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  bio|TEXT|False| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  website|TEXT|False| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  location|TEXT|False| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  facebook|TEXT|False| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  twitter|TEXT|False| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  accessibility|TEXT|False| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  status|TEXT|True|Initial value: 'active'|
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  locale|TEXT|False| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  visibility|TEXT|True|Initial value: 'public'|
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  meta\_title|TEXT|False| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  meta\_description|TEXT|False| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  tour|TEXT|False| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  last\_seen|NUMERIC|False| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  created\_at|NUMERIC|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  created\_by|TEXT|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  updated\_at|NUMERIC|False| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  updated\_by|TEXT|False| |


|**PRIMARY KEY NAME**|**COLUMNS**|**Comentario**|
| :- | :- | :- |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  PK\_users|id| |


|**TYPE / NAME**|**COLUMNS**|**Comentario**|
| :- | :- | :- |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  «index»  users\_email\_unique|email| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  «index»  users\_slug\_unique|slug| |





## **Nombre tabla: webhooks**


|**Nombre columna**|**Tipo Dato**|**NOT NULL**|**Comentario**|
| :- | :- | :- | :- |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  id|TEXT|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  event|TEXT|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  target\_url|TEXT|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  name|TEXT|False| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  secret|TEXT|False| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  api\_version|TEXT|True|Initial value: 'v2'|
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  integration\_id|TEXT|False| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  status|TEXT|True|Initial value: 'available'|
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  last\_triggered\_at|NUMERIC|False| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  last\_triggered\_status|TEXT|False| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  last\_triggered\_error|TEXT|False| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  created\_at|NUMERIC|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  created\_by|TEXT|True| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  updated\_at|NUMERIC|False| |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  updated\_by|TEXT|False| |


|**PRIMARY KEY NAME**|**COLUMNS**|**Comentario**|
| :- | :- | :- |
|![](Aspose.Words.bcb97f2a-b475-45da-8024-63e00b0b3c0a.004.png)  PK\_webhooks|id| |