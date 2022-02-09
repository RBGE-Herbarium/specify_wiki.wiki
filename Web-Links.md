This will be about how to make the different kinds of Web Links.

* [Global Web Link](#Global-Web-Link)
* [URL Field](#URL-Field)

***
## Global Web Link

To set up a Global Web Link there are 3 parts:

1. In the Schema Configuration in Specify, select the field you want to add the Weblink to. In the field format select weblink and then click on the elipses (...)

![](https://user-images.githubusercontent.com/8155743/122388155-7ebf9d00-cf67-11eb-9814-001b3491b0d6.png)

![](https://user-images.githubusercontent.com/8155743/122385194-669a4e80-cf64-11eb-8d4a-3663b1d34eee.png)

Click on the green + to add a new Weblink.

Enter a name - this is what you refer to in the XML form (step 3)
Add a base URL - For example to link to the stable URI for a herbarium specimen enter https://data.rbge.org.uk/herb/<barCode>. This will append the barcode of a preparation to the URL

https://user-images.githubusercontent.com/8155743/122388579-e83fab80-cf67-11eb-99e2-1c5839fb08fc.png

Click OK

2. In the Schema Editor select None in the field formatter. DO NOT select the Web Link that was just created

![](https://user-images.githubusercontent.com/8155743/122386327-b0cfff80-cf65-11eb-81f5-2f82c88654bd.png)

3. In the form  XML:

```xml
<row>
     <cell type="label" labelfor="t2"/>
     <cell type="field" id="t2" name="text2" uitype="text" colspan="10"/>
     <cell type="field" id="WebLink" name="this" uitype="plugin" initialize="name=WebLinkButton;weblink=Repo"/>
</row>
```
The third line needs to be added to create the button to a weblink. The `weblink=Repo` needs to be edited to include the name of the weblink created within the Schema Configuration in Specify, where 'Repo' is the name of the weblink.

This line does not have to be after the field it relates to, it can be in a seperate/different row.

## URL Field 

To set up a URL Field there are 3 parts:

1. In the Schema Configuration in Specify, select the field you want to add the Weblink to. In the field format select weblink and then click on the elipses (...)

![](https://user-images.githubusercontent.com/8155743/122385003-2e930b80-cf64-11eb-8e1a-1fb14c636ec6.PNG)

![](https://user-images.githubusercontent.com/8155743/122385194-669a4e80-cf64-11eb-8d4a-3663b1d34eee.png)

Click on the green + to add a new Weblink.

Enter a name - this is what you refer to in the XML form (step 3)
Add a base URL - in this example the user will be pasting a full URL into the field, so enter the field name (as it is in the left hand side of the Schema Configuration) in <> e.g. <text2>

![](https://user-images.githubusercontent.com/8155743/122385504-ce509980-cf64-11eb-8188-18ae3c515300.png)

Click OK

2. In the Schema Editor select None in the field formatter. DO NOT select the Web Link that was just created

![](https://user-images.githubusercontent.com/8155743/122386327-b0cfff80-cf65-11eb-81f5-2f82c88654bd.png)

3. In the form  XML:

```xml
<row>
     <cell type="label" labelfor="t2"/>
     <cell type="field" id="t2" name="text2" uitype="text" colspan="10"/>
     <cell type="field" id="WebLink" name="this" uitype="plugin" initialize="name=WebLinkButton;weblink=Repo"/>
</row>
```
The third line needs to be added to create the button to a weblink. The `weblink=Repo` needs to be edited to include the name of the weblink created within the Schema Configuration in Specify, where 'Repo' is the name of the weblink.

Once this has been done, make sure that the form XML has been imported and there will now be a Web Link

![](https://user-images.githubusercontent.com/8155743/122386587-f12f7d80-cf65-11eb-94b8-0a60b4570d2b.png)

Any URL added in to the text2 field will be opened when clicking on the Web Link button to the right of the field


