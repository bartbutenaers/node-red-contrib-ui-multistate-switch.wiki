We got some feature requests, to allow this switch to be used as an ordinary button.  However a switch is not a button, so we are not going to turn this node into a button...

The main reason for the request, is that people want to have visual consistency in their dashboards.  They simply want to have buttons with the same look and feel as our multistate switch.  Because both widgets have an entire different look, which looks ugly when you mix them in a single dashboard:

![image](https://user-images.githubusercontent.com/14224149/138178149-d5ebbd4a-2654-4c42-a6b9-aa7ea3aa00bb.png)

However this problem can easily be solved by styling the standard buttons, to make them look the same as a multistate switch:

1. Add a normal dashboard button to your flow, which will be rendered like this in the dashboard:

   ![image](https://user-images.githubusercontent.com/14224149/138176659-a53d38e7-d5bd-4f46-8914-22d4e4c38414.png)

2. Use a dashboard template node, to add the following CSS style to the head of the page:

   ```
   <style id="custom-styles">
      
   .multistate-switch-alike-button > button {
       background-color: var(--nr-dashboard-widgetColor);
       top: 15% !important;
       left: 15% !important;
       border-radius: 2em;
    width: 70% !important;
    height: 70% !important;
    outline: 1px solid var(--nr-dashboard-widgetColor);
    outline-offset: 4px;
    color: white;
   }
   .multistate-switch-alike-button > button:focus {
       outline: 1px solid var(--nr-dashboard-widgetColor) !important;
       outline-offset: 4px !important;
   }
   .multistate-switch-alike-button > button i {
       vertical-align: unset; 
       width: unset;
   }
   .multistate-switch-alike-button > button > span{
       position: absolute;
       top: 50%;
       left: 50%;
       transform: translate(-50%, -50%);
   }
   </style>
   ```

3. Since we only want to apply this style to some buttons, specify that class name in the button node's config screen:

   ![image](https://user-images.githubusercontent.com/14224149/138178610-1e0ea302-21d9-4ae5-8bf6-dca9408e0c9d.png)

   Note that this option is only available in dashboard version 3.0.4 and above!

4. Now the style will be applied by the dashboard to the normal button:

   ![image](https://user-images.githubusercontent.com/14224149/138179074-15e06041-4060-4e18-9866-1a8d550c0796.png)

Below you can find the entire example flow:
```
[{"id":"bb1fee67c84aca1c","type":"ui_button","z":"89f0d8bd2d767438","name":"","group":"b32d31e13299d288","order":2,"width":"6","height":"1","passthru":false,"label":"normal styled button","tooltip":"","color":"","bgcolor":"","className":"multistate-switch-alike-button","icon":"","payload":"","payloadType":"str","topic":"","topicType":"str","x":800,"y":560,"wires":[[]]},{"id":"e7731dddbe92fbf0","type":"ui_template","z":"89f0d8bd2d767438","group":"d1ae1ccfedfa70c5","name":"CSS","order":10,"width":0,"height":0,"format":"<style id=\"custom-styles\">\n   \n.multistate-switch-alike-button > button {\n    background-color: var(--nr-dashboard-widgetColor);\n    top: 15% !important;\n    left: 15% !important;\n    border-radius: 2em;\n    width: 70% !important;\n    height: 70% !important;\n    outline: 1px solid var(--nr-dashboard-widgetColor);\n    outline-offset: 4px;\n    color: white;\n}\n.multistate-switch-alike-button > button:focus {\n    outline: 1px solid var(--nr-dashboard-widgetColor) !important;\n    outline-offset: 4px !important;\n}\n.multistate-switch-alike-button > button i {\n    vertical-align: unset; \n    width: unset;\n}\n.multistate-switch-alike-button > button > span{\n   position: absolute;\n   top: 50%;\n   left: 50%;\n   transform: translate(-50%, -50%);\n}\n</style>","storeOutMessages":true,"fwdInMessages":true,"resendOnRefresh":true,"templateScope":"global","className":"","x":750,"y":520,"wires":[[]]},{"id":"b32d31e13299d288","type":"ui_group","name":"Multistate alike button","tab":"3667e211.c08f0e","order":3,"disp":true,"width":"6","collapse":false},{"id":"d1ae1ccfedfa70c5","type":"ui_group","name":"Default","tab":"b15d581341d0093f","order":1,"disp":false,"width":"8","collapse":false,"className":""},{"id":"3667e211.c08f0e","type":"ui_tab","name":"Showcase","icon":"dashboard","order":1,"disabled":false,"hidden":false},{"id":"b15d581341d0093f","type":"ui_tab","name":"Home","icon":"dashboard","order":3,"disabled":false,"hidden":false}]
```

