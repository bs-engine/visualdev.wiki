数据结构
--------

> 使用JSON格式描述

### 业务实体
```javascript
{
    "name": String,  // 实体名称，使用英文
    "description": String, // 实体说明
    "props": [  // 实体属性
        {
            "name": String, // 属性名称
            "description": String, // 字段说明
            "type": Boolean | String | Number | Object | Array | BSEngineObject, // 字段数据类型，支持基本类型和系统相关业务类型
            "verification":[  // 数据校验，在Get或Set时使用
            ],
            "required": Boolean
        }
    ],
    "actions":[  //  实体行为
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
            "script": String,  // 方法脚本，DSL描述（暂未确定DSL，语法格式采用Go和JS的相同部分，因为最初版本将只支持JS和GO语言），最终编译为目标代码（JS，Go，Java...）
            "trigger": {  // 行为完成后触发的事件
                "success": [String], // 行为完成成功后触发的事件列表
                "fail": [String] //行为失败时触发的事件列表
            } 
        }
    ],
    "events": [  // 事件
        {
            "name": String,        // 事件名称
            "description": String, // 事件描述
            "args": {
                "Id": Integer, // 事件参数总是存在实体ID
                //... 根据需要增加其他参数
            }
        }
    ],
    "enum": [  // 枚举，一般用于实体的状态描述
        {
            "name": String,  // 名称
            "value": Number,  // 值，总是使用数字（整数）
            "description": String // 枚举的说明
        }
    ]
}
```
