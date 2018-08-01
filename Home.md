### 获取事件信息 
#### URL: http://$APISERVER/api/iwos-event/$id
#### 支持格式 JSON
#### HTTP请求方式 GET 
#### 是否需要登录 是
#### 访问授权限制

访问级别：普通接口
频次限制：是
访问权限：readEvent 
#### 请求参数： 
| 请求参数 | 必选 | 类型及范围 | 说明 | 
| ---------- | ------ | ---------- | ----------- | 
| access_token | true | String | OAuth授权后获得。
注：通过HTTP认证头携带时省略。| 
| verbose | false | int | 信息详细级别。| 
| oid | false | string |机构标识。仅系统用户在调用时可以指定，默认为与access_token关联的用户所属机构相同。| 
| $ID | true | string | 事件分析结果标识。|
#### 注意事项 无 
#### 请求消息内容 无 
#### 请求消息字段说明 无 
#### 返回结果 
##### JSON示例

{
"result": $eventInfo
}
 关于错误返回值与错误代码，参见附录一。
#### 返回值字段说明 
|返回值字段 | 字段类型 | 字段说明 | 
| ---------- | ----------- | ---------- |
| Result | object array | 返回的结果对象 | 
| $eventInfo | object | 结果信息 |

#### 其他 无