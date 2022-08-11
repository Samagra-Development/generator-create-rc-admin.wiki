## Technology

The technologies involved in the generator are :
- Yeoman Code Generator 
- React Admin (MUI, React)
- yarn or npm
- JSON

The Yeoman Code Generator has all the major task to perform for the generator. It separates out file archietecture in a sense that no trash files are being generated. The Generator contains two instances, One for Sunbird RC and other for the general purpose admin. Config files which are responsible to display the APIs on the Admin are written in JSON file format.

## Archietecture

The tree representation of the generator is as below.
```
generator-create-rc-admin/
├── generators
│   └── app
│       ├── index.js
│       └── templates
│           ├── general-admin
│           │   ├── data.json
│           │   ├── package.json
│           │   ├── package-lock.json
│           │   ├── public
│           │   │   ├── favicon.ico
│           │   │   ├── index.html
│           │   │   ├── logo192.png
│           │   │   ├── logo512.png
│           │   │   ├── manifest.json
│           │   │   └── robots.txt
│           │   ├── range.js
│           │   ├── src
│           │   │   ├── app.css
│           │   │   ├── App.js
│           │   │   ├── components
│           │   │   │   ├── fields.js
│           │   │   │   └── schemas
│           │   │   │       ├── config.json
│           │   │   │       ├── Institute.json
│           │   │   │       ├── schema-faker.js
│           │   │   │       ├── Student.json
│           │   │   │       └── Teacher.json
│           │   │   ├── essentials
│           │   │   │   ├── authProvider.js
│           │   │   │   ├── Dashboard.js
│           │   │   │   └── RESTdataProvider.js
│           │   │   ├── index.js
│           │   │   ├── reportWebVitals.js
│           │   │   └── test2.js
│           │   ├── test.js
│           │   └── yarn.lock
│           └── sunbird-rc-admin
│               ├── package.json
│               ├── public
│               │   ├── favicon.ico
│               │   ├── index.html
│               │   ├── logo192.png
│               │   ├── logo512.png
│               │   ├── manifest.json
│               │   └── robots.txt
│               ├── src
│               │   ├── app.css
│               │   ├── App.css
│               │   ├── App.js
│               │   ├── App.test.js
│               │   ├── Components
│               │   │   ├── config.json
│               │   │   ├── CreateConfig.json
│               │   │   └── fields.js
│               │   ├── essentials
│               │   │   ├── authProvider.js
│               │   │   ├── Dashboard.js
│               │   │   └── Sunbird_DataProvider.js
│               │   ├── index.css
│               │   ├── index.js
│               │   ├── logo.svg
│               │   ├── reportWebVitals.js
│               │   ├── setupTests.js
│               │   └── UI
│               │       ├── adminAppBar.js
│               │       ├── adminLayout.js
│               │       ├── adminMenu.js
│               │       ├── adminSideBar.js
│               │       └── logo.svg
│               └── yarn.lock
├── LICENSE
├── package.json
├── package-lock.json
└── README.md
```

The `index.js` file inside the `generators/app/` directory is the entry point for the generator. All the code responsible to behave as a top level generator while executing this software comes from this file. 

Next in the `templates` directory, All the templates are stored in folders to keep the generator simple. Currently, We have two templates one `general-admin` which is used for general purpose admin and other for `sunbird-rc-admin` which contains the templating files for Sunbird-RC based Admin. 

- Inside `general-admin` there is `data.json` file. So, If you are hosting your REST or GraphQL APIs locally, You need to paste your data in JSON format in the `data.json` files. Otherwise, You can also write your own dataProvider if it has different endpoint or query archietecture. Ahead of it in the `src/` directory there are files and the components used.

- The `sunbird-rc-admin` comes with its own dataProvider where you don't need to worry much if the APIs are from Sunbird. Just passing the URL would suffice for the dataProvider to work.

Inside the `src/` directory the sub-directories are : 

**`Components`** :   It contains the fields component which gets rendered for CRUD Operations on the Admin. Also, The  `Config` and `Create-Config` files are in this directory. 

**`UI`** : This folder contains the UI files for the React-Admin like Sidebar, AppBar, MenuBar etc. 

**`essentials`** : This folder contains Admin props such as Dashboard, DataProvider and AuthProvider.

