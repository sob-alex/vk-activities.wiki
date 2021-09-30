# Utils

## Functions

<dl>
<dt><a href="#isSomeValueTrueInObject">isSomeValueTrueInObject(targetObject)</a> ⇒ <code>boolean</code></dt>
<dd><p>Сhecks if there are true values</p>
</dd>
<dt><a href="#makeFieldNegative">makeFieldNegative(object, field)</a> ⇒ <code>object</code></dt>
<dd><p>Returns new object with inverted field value</p>
</dd>
<dt><a href="#substract">substract(from, it, byField)</a> ⇒ <code>array</code></dt>
<dd><p>Subtracts one array of objects from another array of objects by field</p>
</dd>
</dl>

<a name="isSomeValueTrueInObject"></a>

## isSomeValueTrueInObject(targetObject) ⇒ <code>boolean</code>
Сhecks if there are true values

**Kind**: global function
**Returns**: <code>boolean</code> - true is some filed has true value

| Param | Type | Description |
| --- | --- | --- |
| targetObject | <code>object</code> | passed object |

<a name="makeFieldNegative"></a>

## makeFieldNegative(object, field) ⇒ <code>object</code>
Returns new object with inverted field value

**Kind**: global function
**Returns**: <code>object</code> - object with inverted value

| Param | Type | Description |
| --- | --- | --- |
| object | <code>object</code> | input object |
| field | <code>string</code> | field to invert |

<a name="substract"></a>

## substract(from, it, byField) ⇒ <code>array</code>
Subtracts one array of objects from another array of objects by field

**Kind**: global function
**Returns**: <code>array</code> - result

| Param | Type | Description |
| --- | --- | --- |
| from | <code>array</code> | minuend |
| it | <code>array</code> | subtrahend |
| byField | <code>string</code> | field by which to subtract |