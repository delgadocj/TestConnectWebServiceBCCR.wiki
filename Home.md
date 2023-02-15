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

# How use the web service

* To subscribe to the economic indicators web service of Central Bank of Costa Rica, enter the following address:
[https://www.bccr.fi.cr/indicadores-economicos/servicio-web](https://www.bccr.fi.cr/indicadores-economicos/servicio-web)

<div style="background: #efd9fd; color:black; padding: 10px; margin-bottom: 20px;">
    <span>&#9432; <b>Note</b></span>

   You must receive an email with your token and a link to activate it.
    </div>

* The official URL of the web service of Central Bank of Costa Rica is:
[https://gee.bccr.fi.cr/Indicadores/Suscripciones/WS/wsindicadoreseconomicos.asmx](https://gee.bccr.fi.cr/Indicadores/Suscripciones/WS/wsindicadoreseconomicos.asmx)

* Next a example of code to consume the web service:
``` CSharp
wsindicadoreseconomicos.wsindicadoreseconomicos myTestObject = new wsindicadoreseconomicos.wsindicadoreseconomicos();

String result = myTestObject.ObtenerIndicadoresEconomicosXML(
                        [Code], 
                        [StartDate], 
                        [EndDate], 
                        [Name], 
                        [Sub-levels], 
                        [Email], 
                        [Token]);
```
The parameters are:
* Code: code of the economic indicador. You can find the complete list of codes [here](https://gee.bccr.fi.cr/Indicadores/Suscripciones/UI/ConsultaIndicadores/ObtenerArchivo).
* StartDate: start date of historical serie of economic indicator. The required format is dd/MM/yyyy.
* EndDate: end date of historical serie of economic indicator. The required format is dd/MM/yyyy.
* Name: your name.
* Sub-levels: sub-levels of economic indicador. Only to some codes. Valid values: S=Yes, N=No.
* Email: your email.
* Token: your token.

# How use this app
You can build and run this app to test the web service. Next an example of execution:

![image](https://user-images.githubusercontent.com/125404079/219147980-71b5ff18-94d0-45bf-ae46-d889cdd33adf.png)
