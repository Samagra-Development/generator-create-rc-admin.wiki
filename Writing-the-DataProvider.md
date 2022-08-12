DataProvider is the main thing which communicates with the API and the React-Admin Dashboard.
Now, The fact is that if you are using the Sunbird created CRUD APIs then you don't need to do anything to your dataProvider since we already have a pre-defined operations compatible for SunbirdRC. All you need to do is just replace the main url in the DataProvider with your URL where your API is hosted. 

To do that go to the `src/essentials/Sunbird_DataProvider.js` and here you need to simply replace 
```JavaScript 
const apiUrl = 'https://dev-shiksha.uniteframework.io/registry/api/v1';
``` 
with the URL of your API. Also, If there has to be one unique ID field which defines all the data uniquely. So, In the current DataProvider we have the unique ID as OSID. If your API has some other Id then you can replace `OSID` with whatever unique ID your API uses. 

If you are using general purpose Admin then for REST implementations locally we have a custom dataProvider which takes into account all the operations but we made it compatible for json-server so, By default we have considered `GET` request for `getList` which is `POST` in case of Sunbird RC. It depends on the APIs and their design. 

For GraphQL implementations we have used `ra-simple-graphql-data` package which is being served by marmelab. But, This is still based on the way your APIs are. In case it doesn't match the working of our Admin DataProvider. You can have a look at the [Writing React-Admin DataProvider](https://marmelab.com/react-admin/DataProviderWriting.html) 
As far as the APIs are concerned for the Localhost using the `json-server` and the `json-graphql-server` Our DataProviders are fine for those use case. You just need to put your data into the `data.json` file inside the top directory of `general-admin/` and it should work great. If your APIs are hosted and uses some other design principles then you can go with writing your custom dataProvider and use our FrontEnd for Quick Prototyping. 