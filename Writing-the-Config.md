Now, Once the files are automaticallly generated using the generator then you make the changes using the Config files. The files that are into the `src/Components/` directory serves the major part of the Admin. 

* `Config.json` : It contains the Array of Object which is reponsible for rendering only the Entities and the fields which are declared inside the Config.json file. In APIs you might have lots of data fields. But, To demonstrate on the Admin you can choose what needs to be shown and what needs to be skipped with the help of this Config File.
* `CreateConfig.json` : The CreateConfig file is similar to Config but may contain extra fields in order to differentaite between what seems like a mandatory data and what needs to be on the Admin. For Example, You want the user to put in their Home Address and the Pin-Code along with State Name and City Name while creating a new entry. But, On Admin You choose not to show the Address or the Pincode and just show City. So, We have a separate CreateConfig to deal with this kind of situations. 
* `fileds.js` : All the React-Admin Components which we use for getting the UI like Having a Field to be shown on the page comes from this file. It contains the Create, Update and List Components which we use for CRUD in the React Admin. 

--- 

### Write a Config File

---
The Config file consists of an Array of Objects. Each Object reflects the particular Entity that comes from the Resource. Let's discuss about the parameters that needs to be inside the Object for a particular entity. 

* `entity` : The value of the Entity key must be same as the endpoint of your APIs. For Example : You have the Student and the Teacher endpoint then the entity value must be same as Student and Teacher. This is target the dataProvider to that particular endpoint.
* `label` : If you want to customize the Title of your entity when it gets rendered on the Admin then you can pass the value into the label. Let's say you want the Student endpoint to be displayed as the Interns as entity heading then you can pass the value as Interns. 
* `icon` : The icon in the Sidebar for each entity can be defined with this parameter. But this comes with the restriction of the available icons on the [Material UI Icons](https://mui.com/material-ui/material-icons/). You can only pass the icon available in the Material UI icons.
* `fields` : This array contains all the table columns which needs to be displayed on the Admin Dashboard. It comes with three parameters as below.
    * `path` : The path of the entity means the particular value which we need to target. For example your API has phoneNumber and emailID as the keys. And if you want to show them on the admin then you need to set the path key to the email or the phoneNumber. 
    * `header` : Once you target the particular value in the API body, You can update the heading of the table column header for a particular column using header key.
    * `type` : The type of the field gets decided by using this type parameter. It only allows the types which are actually provided by the [React Admin Input Field](https://marmelab.com/react-admin/Fields.html). Here you can basically pass the type which you want and we can render that corresponding field for you. For Example you can pass "Text" or the "Email" and this in the react admin gets rendered as the <TextField> or the <EmailField> .

Sample Config File to which you can refer is as shown below : 
```JSON
[
    {
        "entity": "Student",
        "label": "Student",
        "icon": "List",
        "fields": [
            {
                "path": "firstName",
                "header": "First Name",
                "type": "Text"
            },
            {
                "path": "middleName",
                "header": "Middle Name",
                "type": "Text"
            },
            {
                "path": "lastName",
                "header": "Last Name",
                "type": "Text"
            },
            {
                "path": "gender",
                "header": "Gender",
                "type": "Text"
            }
        ]
    }
]
```
---