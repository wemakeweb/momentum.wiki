Momentumjs serves different default index files depending on the environment momentumjs is running in. If you want to override the default index file (eg. to add custom meta tags etc.) provide a `index.html` file in your app root path. The Index file must contain the following [ejs template](https://github.com/tj/ejs) tags in order to render the application correctly: 

`<%= title %>` - application title

`<%- imports %>` - script tags to import momentum and your app code

`<%- body ->` - prerenderd application html

For example:

```html
 <!doctype html>
 <html>
	<head>
	<title><%= title %></title>
	<%- imports %>
	</head>
	<body>
	<%- body %>
	</body>
</html>
```