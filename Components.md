to create components you use  
```lua  
windux:Create(Instance parent, string className, array data)  
```  
  
parent - the parent of the component - CreateWindow returns the inside frame which would be used in here, you can also use ComponentList or GroupBox as a parent  
className - the name of the component  
data - component properties  
  
# Label  
creates a label  
  
## Properties  
text - The text in the label  
pos - Position UDim2  
size - Size UDim2  
rot - Rotation Double  
textcolor - Text Color Color3  
font - Text font Font  
fontsize - Text size Double  
alignx - X Alignment Enum  
aligny - Y Alignment Enum  
bgcolor - Background color Color3  
  
# Button  
creates a button - can be handled by using MouseButton1Up or other handlers  
  
## Properties  
text - The text in the button  
pos - Position UDim2  
size - Size UDim2  
rot - Rotation Double  
textcolor - Text Color Color3  
font - Text font Font  
fontsize - Text size Double  
alignx - X Alignment Enum  
aligny - Y Alignment Enum  
bgcolor - Background color Color3  
  
# TextBox  
creates a textbox  
  
## Properties  
text - The text in the textbox  
placeholder - Text placeholder  
pos - Position UDim2  
size - Size UDim2  
rot - Rotation Double  
textcolor - Text Color Color3  
font - Text font Font  
fontsize - Text size Double  
alignx - X Alignment Enum  
aligny - Y Alignment Enum  
bgcolor - Background color Color3  
bordercolor - border color Color3  
  
# GroupBox  
creates a groupbox which acts like a second window inside yours but without dragging and no exitting  
  
## Properties  
pos - Position UDim2  
size - Size UDim2  
title - Box Label Text  
font - Text font Font  
  
# NumericInput  
same as InputBox but only numerical  
  
## Properties  
text - The text in the textbox  
placeholder - Text placeholder  
pos - Position UDim2  
size - Size UDim2  
rot - Rotation Double  
textcolor - Text Color Color3  
font - Text font Font  
fontsize - Text size Double  
alignx - X Alignment Enum  
aligny - Y Alignment Enum  
bgcolor - Background color Color3  
bordercolor - border color Color3  
  
# Toggle
creates a toggle switch (not fully finished, should work)  
To get value, use toggle.Checked.Value  
  
## Properties  
xw - Width X double  
text - Checkbox Label string  
pos - position UDim2
  
# ComponentList 
just a box that can be used as a parent for commponents, uses UIListLayout  
  
## Properties  
bgcolor - background color Color3  
pos - position UDim2  
size - size UDim2  
  
# List  
box that contains items  
 
## Properties
bgcolor - background color Color3  
pos - position UDim2  
size - size UDim2  
items - list of items  (array string)
OnSelectedIndexChanged - gets called with args (indexOfSelection) function called when selection changed

# Image  
image view  
  
## Properties  
pos - position of image UDim2  
size - size of image UDim2  
image - image id String  
bgcolor - background color Color3  
bgtrans - background transparency Double  

# ImageBtn
same as Image but has child BtnHandler which can use to get click events like MouseButton1Up  
  
## Properties  
pos - position of image UDim2  
size - size of image UDim2  
image - image id String  
bgcolor - background color Color3  
bgtrans - background transparency Double  
  
# Canvas  
Creates a flat canvas to let you create art  
  
## Properties  
pos - position of canvas UDim2  
size - size of canvas UDim2  
color - color of canvas Color3  
transparency - transparency of canvas Double  

more coming soon  
