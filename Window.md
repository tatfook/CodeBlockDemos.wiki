# Window与MCML UI

## 数据绑定演示
支持button, editbox, label, slidebar, progressbar, checkbox

```lua
test = {key=1, checked=true, slider=1}

function getText()
    return tostring(test.key*1000)
end

function setText(value)
    test.key = (tonumber(value) or 0) * 1000
end

local wnd = window([[ 
<div style="padding:10px;background-color:lightgreen;color:#000000"> 
    <pe:label style="width:90px;text-align:left;color:red" 
        value='<%=tostring(test.key)%>'   getter="value" /> 
    <input type="button" style="width:90px" 
        value='<%=getText()%>'   tooltip='<%=getText()%>'   getter="value;tooltip" /> 
    <div style="margin-top:5px;">
        raw set: 
        <input type = "text" style="width:90px" 
            value='<%=tostring(test.key)%>'   getter="value" setter="value:test.key" />
    </div>
    <div style="margin-top:5px;">
        setter func: 
        <input type = "text" style="width:90px" 
                value='<%=tostring(test.key)%>'   setter="value:setText" />
    </div>
    <div style="margin-top:5px;">
        <input type="checkbox" checked='<%=test.checked%>' getter="checked" setter="checked:test.checked"/>check box
        <pe:label style="text-align:left;color:red" value='<%=tostring(test.checked)%>'   getter="value" />  
    </div>
    <div style="margin-top:5px;">
        <pe:progressbar style="width:200px" Minimum="0" Maximum="200" value='<%=test.slider%200 %>'   getter="value" />  
    </div>
    <div style="margin-top:5px;">
        <pe:sliderbar style="width:150px" min="0" max="200" value='<%=test.slider%200 %>'   setter="value:test.slider" />  
        <pe:label style="text-align:left;color:red"  value='<%=tostring(test.slider)%>'   getter="value" /> 
    </div>
</div> 
]], "_lt", 0, 0, 300, 150)


while(true) do
    test.key = (tonumber(test.key) or 0) + 1
    test.checked = (test.key%100) < 50
    test.slider = test.slider + 1;
    wait(0.01)
end
```