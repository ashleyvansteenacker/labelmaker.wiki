**Disclaimer:** This is just what I figured out to get this to work. The way I'm doing my requests might not be the best way of doing it. So feel free to let me know a better way of making my requests.

## Overview
Dymo’s .JS library and other SDK’s can be found here:
[Dymo Developers](http://developers.dymo.com/category/sdk-samples/)

The Dymo Label Software offers a Webservice called DymoWebService (DWS).
This is used for online pages to integrate with Dymo LabelWriter printers.

DWS acts as a middleman between a web page and the labelWriter software.
DWS has a test page that's hosted at: https://127.0.0.1:41951/DYMO/DLS/Printing/Check
The certificate that's used is self signed. So keep that in mind when making requests

## Understanding the request and Dymo XML format:
Here is what a typical post request for a print looks like.
* **Type:** application/x-www-form-urlencoded
* **labelSetXml:** Data that get's passed to the Object data. (In the app I haven't done that via the Label XML)
* **labelXml:** Layout of the Label you want to print
* **printParamsXml:**
* **printerName:** (Name of printer, _see getting printer name_ below)
* **Request URL:** https://127.0.0.1:41951/DYMO/DLS/Printing/PrintLabel2

Getting the printer Name:
That's easily done by getinig data from https://127.0.0.1:41951/DYMO/DLS/Printing/GetPrinters

The XML file can be generated using The Dymo Label Software (DLS)

Here is the data that I send in the **labelXml**

```xml
<?xml version="1.0" encoding="utf-8"?>
<DieCutLabel Version="8.0" Units="twips">
	<PaperOrientation>Landscape</PaperOrientation>
	<Id>LargeAddress</Id>
	<IsOutlined>false</IsOutlined>
	<PaperName>30321 Large Address</PaperName> <!--This number can be found on the back of the label--> 
	<DrawCommands>
		<RoundRectangle X="0" Y="0" Width="2025" Height="5020" Rx="270" Ry="270" />
	</DrawCommands>
	<ObjectInfo>
		<TextObject> <!--This is called a Text Block in DLS -->
			<Name>TEXT</Name>
			<ForeColor Alpha="255" Red="0" Green="0" Blue="0" />
			<BackColor Alpha="0" Red="255" Green="255" Blue="255" />
			<LinkedObjectName />
			<Rotation>Rotation0</Rotation>
			<IsMirrored>False</IsMirrored>
			<IsVariable>False</IsVariable>
			<GroupID>-1</GroupID>
			<IsOutlined>False</IsOutlined>
			<HorizontalAlignment>Left</HorizontalAlignment>
			<VerticalAlignment>Top</VerticalAlignment>
			<TextFitMode>ShrinkToFit</TextFitMode>
			<UseFullFontHeight>True</UseFullFontHeight>
			<Verticalized>False</Verticalized>
			<StyledText>
				<Element>
					<String xml:space="preserve">BEXXXXX</String>
					<Attributes>
						<Font Family="Arial" Size="72" Bold="True" Italic="False" Underline="False" Strikeout="False" />
						<ForeColor Alpha="255" Red="0" Green="0" Blue="0" HueScale="100" />
					</Attributes>
				</Element>
			</StyledText>
		</TextObject>
		<Bounds X="322" Y="195.000000000001" Width="4613" Height="1236" />
	</ObjectInfo>
	<ObjectInfo>
		<TextObject>
			<Name>TEXT_1</Name>
			<ForeColor Alpha="255" Red="0" Green="0" Blue="0" />
			<BackColor Alpha="0" Red="255" Green="255" Blue="255" />
			<LinkedObjectName />
			<Rotation>Rotation0</Rotation>
			<IsMirrored>False</IsMirrored>
			<IsVariable>False</IsVariable>
			<GroupID>-1</GroupID>
			<IsOutlined>False</IsOutlined>
			<HorizontalAlignment>Left</HorizontalAlignment>
			<VerticalAlignment>Top</VerticalAlignment>
			<TextFitMode>ShrinkToFit</TextFitMode>
			<UseFullFontHeight>True</UseFullFontHeight>
			<Verticalized>False</Verticalized>
			<StyledText>
				<Element>
					<String xml:space="preserve">Side</String>
					<Attributes>
						<Font Family="Arial" Size="12" Bold="False" Italic="False" Underline="False" Strikeout="False" />
						<ForeColor Alpha="255" Red="0" Green="0" Blue="0" HueScale="100" />
					</Attributes>
				</Element>
			</StyledText>
		</TextObject>
		<Bounds X="338.999999999999" Y="1460" Width="4512" Height="479.999999999999" />
	</ObjectInfo>
</DieCutLabel>
```

If the Request was successful you should receive a Json response as following:
* **Content:** True