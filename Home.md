# How to create a windows client to consume a web service in Visual Studio 2022

1. Open Visual Studio and choose the option **"Create a new project"**
![image](https://user-images.githubusercontent.com/125404079/219089316-812c3f58-897a-4abd-b281-f2fb1801795b.png)

2. Type windows in the search bar and choose the template **"Windows Forms App (.NET Framework)"**.

![image](https://user-images.githubusercontent.com/125404079/219090241-8dea9e67-9ed9-4e19-8941-5067e56e6612.png)

**Note:** the template **"Windows Forms App"** (without .NET Framework) use NET Core and it is more oriented to consume APIs and WCF Services.

# How to add the web service reference in Visual Studio 2022

1. Right click on the solution and choose **Add --> Service Reference...**

![image](https://user-images.githubusercontent.com/125404079/218872180-0d496699-bb59-4ae5-8384-829e3c14977a.png)

2. Click on the option "Advanced..."

![image](https://user-images.githubusercontent.com/125404079/218872777-0ddbc3ef-201e-4ae5-99b3-1ff498c31f8a.png)

3. Click on the option "Add Web Reference..."

![image](https://user-images.githubusercontent.com/125404079/218872982-ce0294b9-edde-43fc-b867-d1ba9697a76e.png)

4. On the screen displayed paste the URL of the webservice [https://gee.bccr.fi.cr/Indicadores/Suscripciones/WS/wsindicadoreseconomicos.asmx](https://gee.bccr.fi.cr/Indicadores/Suscripciones/WS/wsindicadoreseconomicos.asmx) in the field URL. Then click the go button. Set a name to the reference in the field **"Web reference name"** and click the button **"Add Reference"**.

![image](https://user-images.githubusercontent.com/125404079/218874908-bc56588c-4d72-4df3-b6a5-fd27a3f7faa3.png)



