Unlike some other Node-RED node (e.g. dashboard Switch node), the multistate-switch node has no icon-related settings in its config screen.  Instead html content is allowed inside the option labels, which offers a lot of flexibility.

## Iconify
For example following option labels:

![image](https://user-images.githubusercontent.com/14224149/131458036-d429f9f9-d05a-4146-9a06-b292bd4c2690.png)

Will result in a switch like this:

![image](https://user-images.githubusercontent.com/14224149/131458116-2ceb3b6e-eaab-4550-8ce7-cfcd440fa0e0.png)

## Fontawesome and Material design
The first explains how to show a FontAwesome icon, and the second on a Material design icon:
![image](https://user-images.githubusercontent.com/14224149/131458213-0b237fb6-6cd5-41b7-93a4-dc9a83a08b96.png)

Will result in a switch like this:

![image](https://user-images.githubusercontent.com/14224149/131458429-38b9d1d6-ea7a-4e27-b457-16a8214b7ed6.png)


## Example flow
```
[{"id":"8485d3fa.78a46","type":"ui_multistate_switch","z":"c93ec0f3.64b248","name":"MSS with icons","group":"621f3245.59d80c","order":6,"width":"6","height":"1","label":"<i class=\"fa fa-user\"></i>","stateField":"payload","enableField":"enable","rounded":true,"useThemeColors":false,"hideSelectedLabel":false,"multilineLabel":false,"options":[{"label":"<span class=\"iconify-inline\" data-icon=\"noto:dog\"> Dog</span><span> Dog</span>","value":"option_0","valueType":"str","color":"#009933"},{"label":"<span>Cat </span><span data-icon=\"emojione-v1:cat-face\" class=\"iconify\" data-inline=\"true\"></span>","value":"option_1","valueType":"str","color":"#d6d6d6"},{"label":"<i class=\"fa fa-home\"></i>","value":"option_2","valueType":"str","color":"#ff6666"},{"label":"<span style=\"font-size:18px;\" class=\"material-icons\">home</span>","value":"option_3","valueType":"str","color":"#009999"}],"x":720,"y":780,"wires":[[]]},{"id":"c4544436.d876f8","type":"ui_template","z":"c93ec0f3.64b248","group":"621f3245.59d80c","name":"Allow iconify 2.0","order":10,"width":0,"height":0,"format":"<script src=\"https://code.iconify.design/2/2.0.3/iconify.min.js\"></script>","storeOutMessages":true,"fwdInMessages":true,"resendOnRefresh":true,"templateScope":"global","x":720,"y":740,"wires":[[]]},{"id":"621f3245.59d80c","type":"ui_group","name":"Default","tab":"39f46c04.da4d54","order":1,"disp":true,"width":"6","collapse":false},{"id":"39f46c04.da4d54","type":"ui_tab","name":"Home","icon":"dashboard","disabled":false,"hidden":false}]
```