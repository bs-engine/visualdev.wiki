数据结构
--------

> 使用JSON格式描述

### 业务实体
```javascript
{
    "name": String,
    "fields": {
        ["name"]: {
            "type": String | Number | Object | Array | Entity,
            "verification":[
            ],
            "required": Boolean
        }
    },
    "methods":[
        {
            "name": String,
            "params": [
            ]
        }
    ]
}
```
