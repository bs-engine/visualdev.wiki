数据结构
--------

> 使用JSON格式描述

### 业务实体
```javascript
{
    "name": String,  // 实体名称，使用英文
    "description": String, // 实体说明
    "props": {  // 实体属性
        ["name"]: {
            "description": String, // 字段说明
            "type": Boolean | String | Number | Object | Array | BSEngineObject, // 字段数据类型，支持基本类型和系统相关业务类型
            "verification":[  // 数据校验，在Get或Set时使用
            ],
            "required": Boolean
        }
    },
    "methods":[  //  实体方法
        {
            "name": String,  // 方法名称
            "description": String, // 方法说明
            "params": [    // 方法参数
                {
                    "name": String,  // 参数名称
                    "description": String, // 参数描述
                    "type": Boolean | Number | String | Array | Object | BSEngineObject,
                    "required": Boolean, // 是否必要
                    "verification": [] // 参数校验
                }
            ],
            "script": String  // 方法脚本，DSL描述（暂未确定DSL），最终编译为目标代码（JS，Go，Java...）
        }
    ],
    "events": {  // 事件
        ["eventName"]: {
            args: {
                Id: Integer, // 实体ID
                //... 根据需要增加其他参数
            }
        }
    }
}
```
