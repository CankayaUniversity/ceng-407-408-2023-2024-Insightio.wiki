# 1. Introduction  
The Insightio platform provides crowd/object counting and tracking solutions for businesses. Users have the capability to establish an account, acquire a commercial license, set up cameras, and define the classes of tracked objects. In this section, Insightio is described in broad strokes.

## 1.1. Purpose
This SRS is about the Insightio platform, which provides solutions for crowd/object counting and tracking to businesses. In 1. Introduction section, we aimed to give a brief information about the purpose and scope of our system. The 2. General Description section splits into four parts: 2.1 Glossary, include any specialized jargon and terminology used by the system, 2.2 User Characteristics, explains the features of the users, 2.3 Overview of Functional Requirements, describes the functions briefly which are used in the system, 2.4 General Constraints and Assumptions, the system's limits and expectations are defined. The following section, 3. Specific Requirements, comprises three units: 3.1 Interface Requirements, which delineates features for the user interface, such as account setup, camera configuration, and access to statistical data. 3.2 Detailed Function Requirement describes functions with specifications designed based on test-ability principles. 3.3 Non-Functional Requirements elucidate performance and hardware type requirements. The 4. Analysis UML section is composed of two parts: 4.1 Use Cases : This section elaborates in detail on how users will interact with the system and carry out tasks. 4.2 Functional Modeling (DFD): This section, demonstrating the system's boundaries through data flow diagrams, assists us in comprehending the functioning of the system. Additionally, it clarifies the relationships between objects through a data dictionary. The 5. References section encompasses the resources used in the document, including literature, documents, and source materials referenced during analysis and design.

## 1.2. Scope

The Insightio platform offers crowd/object counting and tracking solutions for businesses. When businesses need periodic statistics on specific object counts, they can utilize the Insightio platform.

A business looking to use the platform must first create an account and purchase a suitable license for commercial use. Once the business has an account on the platform, they can begin their operations by adding cameras and specifying the object classes they want to track. Optionally, they can limit counting in certain areas on camera images.

Once a customer defines and configures cameras on the platform, they can access statistics related to the previously determined object counts. When camera configurations are complete, Insightio performs the real counting and tracking of objects. The data on the number of objects captured by the platform is processed to create visualizations, such as graphs and drawings, presenting statistics based on the preferred time frame (day, week, month, year, etc.) for the user.
              

# 2. General Description

## 2.1. Glossary   

<html xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:w="urn:schemas-microsoft-com:office:word"
xmlns:m="http://schemas.microsoft.com/office/2004/12/omml"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Word.Document>
<meta name=Generator content="Microsoft Word 15">
<meta name=Originator content="Microsoft Word 15">
<link rel=File-List
href="file:///C:/Users/ealtunok/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<!--[if gte mso 9]><xml>
 <o:OfficeDocumentSettings>
  <o:AllowPNG/>
 </o:OfficeDocumentSettings>
</xml><![endif]-->
<link rel=themeData
href="file:///C:/Users/ealtunok/AppData/Local/Temp/msohtmlclip1/01/clip_themedata.thmx">
<link rel=colorSchemeMapping
href="file:///C:/Users/ealtunok/AppData/Local/Temp/msohtmlclip1/01/clip_colorschememapping.xml">
<!--[if gte mso 9]><xml>
 <w:WordDocument>
  <w:View>Normal</w:View>
  <w:Zoom>0</w:Zoom>
  <w:TrackMoves/>
  <w:TrackFormatting/>
  <w:PunctuationKerning/>
  <w:ValidateAgainstSchemas/>
  <w:SaveIfXMLInvalid>false</w:SaveIfXMLInvalid>
  <w:IgnoreMixedContent>false</w:IgnoreMixedContent>
  <w:AlwaysShowPlaceholderText>false</w:AlwaysShowPlaceholderText>
  <w:DoNotPromoteQF/>
  <w:LidThemeOther>EN-US</w:LidThemeOther>
  <w:LidThemeAsian>X-NONE</w:LidThemeAsian>
  <w:LidThemeComplexScript>X-NONE</w:LidThemeComplexScript>
  <w:Compatibility>
   <w:BreakWrappedTables/>
   <w:SnapToGridInCell/>
   <w:WrapTextWithPunct/>
   <w:UseAsianBreakRules/>
   <w:DontGrowAutofit/>
   <w:SplitPgBreakAndParaMark/>
   <w:EnableOpenTypeKerning/>
   <w:DontFlipMirrorIndents/>
   <w:OverrideTableStyleHps/>
  </w:Compatibility>
  <m:mathPr>
   <m:mathFont m:val="Cambria Math"/>
   <m:brkBin m:val="before"/>
   <m:brkBinSub m:val="&#45;-"/>
   <m:smallFrac m:val="off"/>
   <m:dispDef/>
   <m:lMargin m:val="0"/>
   <m:rMargin m:val="0"/>
   <m:defJc m:val="centerGroup"/>
   <m:wrapIndent m:val="1440"/>
   <m:intLim m:val="subSup"/>
   <m:naryLim m:val="undOvr"/>
  </m:mathPr></w:WordDocument>
</xml><![endif]--><!--[if gte mso 9]><xml>
 <w:LatentStyles DefLockedState="false" DefUnhideWhenUsed="false"
  DefSemiHidden="false" DefQFormat="false" DefPriority="99"
  LatentStyleCount="375">
  <w:LsdException Locked="false" Priority="0" QFormat="true" Name="Normal"/>
  <w:LsdException Locked="false" Priority="9" QFormat="true" Name="heading 1"/>
  <w:LsdException Locked="false" Priority="9" SemiHidden="true"
   UnhideWhenUsed="true" QFormat="true" Name="heading 2"/>
  <w:LsdException Locked="false" Priority="9" SemiHidden="true"
   UnhideWhenUsed="true" QFormat="true" Name="heading 3"/>
  <w:LsdException Locked="false" Priority="9" SemiHidden="true"
   UnhideWhenUsed="true" QFormat="true" Name="heading 4"/>
  <w:LsdException Locked="false" Priority="9" SemiHidden="true"
   UnhideWhenUsed="true" QFormat="true" Name="heading 5"/>
  <w:LsdException Locked="false" Priority="9" SemiHidden="true"
   UnhideWhenUsed="true" QFormat="true" Name="heading 6"/>
  <w:LsdException Locked="false" Priority="9" SemiHidden="true"
   UnhideWhenUsed="true" QFormat="true" Name="heading 7"/>
  <w:LsdException Locked="false" Priority="9" SemiHidden="true"
   UnhideWhenUsed="true" QFormat="true" Name="heading 8"/>
  <w:LsdException Locked="false" Priority="9" SemiHidden="true"
   UnhideWhenUsed="true" QFormat="true" Name="heading 9"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="index 1"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="index 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="index 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="index 4"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="index 5"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="index 6"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="index 7"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="index 8"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="index 9"/>
  <w:LsdException Locked="false" Priority="39" SemiHidden="true"
   UnhideWhenUsed="true" Name="toc 1"/>
  <w:LsdException Locked="false" Priority="39" SemiHidden="true"
   UnhideWhenUsed="true" Name="toc 2"/>
  <w:LsdException Locked="false" Priority="39" SemiHidden="true"
   UnhideWhenUsed="true" Name="toc 3"/>
  <w:LsdException Locked="false" Priority="39" SemiHidden="true"
   UnhideWhenUsed="true" Name="toc 4"/>
  <w:LsdException Locked="false" Priority="39" SemiHidden="true"
   UnhideWhenUsed="true" Name="toc 5"/>
  <w:LsdException Locked="false" Priority="39" SemiHidden="true"
   UnhideWhenUsed="true" Name="toc 6"/>
  <w:LsdException Locked="false" Priority="39" SemiHidden="true"
   UnhideWhenUsed="true" Name="toc 7"/>
  <w:LsdException Locked="false" Priority="39" SemiHidden="true"
   UnhideWhenUsed="true" Name="toc 8"/>
  <w:LsdException Locked="false" Priority="39" SemiHidden="true"
   UnhideWhenUsed="true" Name="toc 9"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Normal Indent"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="footnote text"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="annotation text"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="header"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="footer"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="index heading"/>
  <w:LsdException Locked="false" Priority="35" SemiHidden="true"
   UnhideWhenUsed="true" QFormat="true" Name="caption"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="table of figures"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="envelope address"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="envelope return"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="footnote reference"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="annotation reference"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="line number"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="page number"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="endnote reference"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="endnote text"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="table of authorities"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="macro"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="toa heading"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Bullet"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Number"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List 4"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List 5"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Bullet 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Bullet 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Bullet 4"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Bullet 5"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Number 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Number 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Number 4"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Number 5"/>
  <w:LsdException Locked="false" Priority="10" QFormat="true" Name="Title"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Closing"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Signature"/>
  <w:LsdException Locked="false" Priority="1" SemiHidden="true"
   UnhideWhenUsed="true" Name="Default Paragraph Font"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Body Text"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Body Text Indent"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Continue"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Continue 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Continue 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Continue 4"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Continue 5"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Message Header"/>
  <w:LsdException Locked="false" Priority="11" QFormat="true" Name="Subtitle"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Salutation"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Date"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Body Text First Indent"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Body Text First Indent 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Note Heading"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Body Text 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Body Text 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Body Text Indent 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Body Text Indent 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Block Text"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Hyperlink"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="FollowedHyperlink"/>
  <w:LsdException Locked="false" Priority="22" QFormat="true" Name="Strong"/>
  <w:LsdException Locked="false" Priority="20" QFormat="true" Name="Emphasis"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Document Map"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Plain Text"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="E-mail Signature"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Top of Form"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Bottom of Form"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Normal (Web)"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Acronym"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Address"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Cite"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Code"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Definition"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Keyboard"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Preformatted"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Sample"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Typewriter"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Variable"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Normal Table"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="annotation subject"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="No List"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Outline List 1"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Outline List 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Outline List 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Simple 1"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Simple 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Simple 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Classic 1"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Classic 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Classic 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Classic 4"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Colorful 1"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Colorful 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Colorful 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Columns 1"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Columns 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Columns 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Columns 4"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Columns 5"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Grid 1"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Grid 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Grid 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Grid 4"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Grid 5"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Grid 6"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Grid 7"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Grid 8"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table List 1"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table List 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table List 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table List 4"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table List 5"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table List 6"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table List 7"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table List 8"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table 3D effects 1"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table 3D effects 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table 3D effects 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Contemporary"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Elegant"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Professional"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Subtle 1"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Subtle 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Web 1"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Web 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Web 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Balloon Text"/>
  <w:LsdException Locked="false" Priority="39" Name="Table Grid"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Theme"/>
  <w:LsdException Locked="false" SemiHidden="true" Name="Placeholder Text"/>
  <w:LsdException Locked="false" Priority="1" QFormat="true" Name="No Spacing"/>
  <w:LsdException Locked="false" Priority="60" Name="Light Shading"/>
  <w:LsdException Locked="false" Priority="61" Name="Light List"/>
  <w:LsdException Locked="false" Priority="62" Name="Light Grid"/>
  <w:LsdException Locked="false" Priority="63" Name="Medium Shading 1"/>
  <w:LsdException Locked="false" Priority="64" Name="Medium Shading 2"/>
  <w:LsdException Locked="false" Priority="65" Name="Medium List 1"/>
  <w:LsdException Locked="false" Priority="66" Name="Medium List 2"/>
  <w:LsdException Locked="false" Priority="67" Name="Medium Grid 1"/>
  <w:LsdException Locked="false" Priority="68" Name="Medium Grid 2"/>
  <w:LsdException Locked="false" Priority="69" Name="Medium Grid 3"/>
  <w:LsdException Locked="false" Priority="70" Name="Dark List"/>
  <w:LsdException Locked="false" Priority="71" Name="Colorful Shading"/>
  <w:LsdException Locked="false" Priority="72" Name="Colorful List"/>
  <w:LsdException Locked="false" Priority="73" Name="Colorful Grid"/>
  <w:LsdException Locked="false" Priority="60" Name="Light Shading Accent 1"/>
  <w:LsdException Locked="false" Priority="61" Name="Light List Accent 1"/>
  <w:LsdException Locked="false" Priority="62" Name="Light Grid Accent 1"/>
  <w:LsdException Locked="false" Priority="63" Name="Medium Shading 1 Accent 1"/>
  <w:LsdException Locked="false" Priority="64" Name="Medium Shading 2 Accent 1"/>
  <w:LsdException Locked="false" Priority="65" Name="Medium List 1 Accent 1"/>
  <w:LsdException Locked="false" SemiHidden="true" Name="Revision"/>
  <w:LsdException Locked="false" Priority="34" QFormat="true"
   Name="List Paragraph"/>
  <w:LsdException Locked="false" Priority="29" QFormat="true" Name="Quote"/>
  <w:LsdException Locked="false" Priority="30" QFormat="true"
   Name="Intense Quote"/>
  <w:LsdException Locked="false" Priority="66" Name="Medium List 2 Accent 1"/>
  <w:LsdException Locked="false" Priority="67" Name="Medium Grid 1 Accent 1"/>
  <w:LsdException Locked="false" Priority="68" Name="Medium Grid 2 Accent 1"/>
  <w:LsdException Locked="false" Priority="69" Name="Medium Grid 3 Accent 1"/>
  <w:LsdException Locked="false" Priority="70" Name="Dark List Accent 1"/>
  <w:LsdException Locked="false" Priority="71" Name="Colorful Shading Accent 1"/>
  <w:LsdException Locked="false" Priority="72" Name="Colorful List Accent 1"/>
  <w:LsdException Locked="false" Priority="73" Name="Colorful Grid Accent 1"/>
  <w:LsdException Locked="false" Priority="60" Name="Light Shading Accent 2"/>
  <w:LsdException Locked="false" Priority="61" Name="Light List Accent 2"/>
  <w:LsdException Locked="false" Priority="62" Name="Light Grid Accent 2"/>
  <w:LsdException Locked="false" Priority="63" Name="Medium Shading 1 Accent 2"/>
  <w:LsdException Locked="false" Priority="64" Name="Medium Shading 2 Accent 2"/>
  <w:LsdException Locked="false" Priority="65" Name="Medium List 1 Accent 2"/>
  <w:LsdException Locked="false" Priority="66" Name="Medium List 2 Accent 2"/>
  <w:LsdException Locked="false" Priority="67" Name="Medium Grid 1 Accent 2"/>
  <w:LsdException Locked="false" Priority="68" Name="Medium Grid 2 Accent 2"/>
  <w:LsdException Locked="false" Priority="69" Name="Medium Grid 3 Accent 2"/>
  <w:LsdException Locked="false" Priority="70" Name="Dark List Accent 2"/>
  <w:LsdException Locked="false" Priority="71" Name="Colorful Shading Accent 2"/>
  <w:LsdException Locked="false" Priority="72" Name="Colorful List Accent 2"/>
  <w:LsdException Locked="false" Priority="73" Name="Colorful Grid Accent 2"/>
  <w:LsdException Locked="false" Priority="60" Name="Light Shading Accent 3"/>
  <w:LsdException Locked="false" Priority="61" Name="Light List Accent 3"/>
  <w:LsdException Locked="false" Priority="62" Name="Light Grid Accent 3"/>
  <w:LsdException Locked="false" Priority="63" Name="Medium Shading 1 Accent 3"/>
  <w:LsdException Locked="false" Priority="64" Name="Medium Shading 2 Accent 3"/>
  <w:LsdException Locked="false" Priority="65" Name="Medium List 1 Accent 3"/>
  <w:LsdException Locked="false" Priority="66" Name="Medium List 2 Accent 3"/>
  <w:LsdException Locked="false" Priority="67" Name="Medium Grid 1 Accent 3"/>
  <w:LsdException Locked="false" Priority="68" Name="Medium Grid 2 Accent 3"/>
  <w:LsdException Locked="false" Priority="69" Name="Medium Grid 3 Accent 3"/>
  <w:LsdException Locked="false" Priority="70" Name="Dark List Accent 3"/>
  <w:LsdException Locked="false" Priority="71" Name="Colorful Shading Accent 3"/>
  <w:LsdException Locked="false" Priority="72" Name="Colorful List Accent 3"/>
  <w:LsdException Locked="false" Priority="73" Name="Colorful Grid Accent 3"/>
  <w:LsdException Locked="false" Priority="60" Name="Light Shading Accent 4"/>
  <w:LsdException Locked="false" Priority="61" Name="Light List Accent 4"/>
  <w:LsdException Locked="false" Priority="62" Name="Light Grid Accent 4"/>
  <w:LsdException Locked="false" Priority="63" Name="Medium Shading 1 Accent 4"/>
  <w:LsdException Locked="false" Priority="64" Name="Medium Shading 2 Accent 4"/>
  <w:LsdException Locked="false" Priority="65" Name="Medium List 1 Accent 4"/>
  <w:LsdException Locked="false" Priority="66" Name="Medium List 2 Accent 4"/>
  <w:LsdException Locked="false" Priority="67" Name="Medium Grid 1 Accent 4"/>
  <w:LsdException Locked="false" Priority="68" Name="Medium Grid 2 Accent 4"/>
  <w:LsdException Locked="false" Priority="69" Name="Medium Grid 3 Accent 4"/>
  <w:LsdException Locked="false" Priority="70" Name="Dark List Accent 4"/>
  <w:LsdException Locked="false" Priority="71" Name="Colorful Shading Accent 4"/>
  <w:LsdException Locked="false" Priority="72" Name="Colorful List Accent 4"/>
  <w:LsdException Locked="false" Priority="73" Name="Colorful Grid Accent 4"/>
  <w:LsdException Locked="false" Priority="60" Name="Light Shading Accent 5"/>
  <w:LsdException Locked="false" Priority="61" Name="Light List Accent 5"/>
  <w:LsdException Locked="false" Priority="62" Name="Light Grid Accent 5"/>
  <w:LsdException Locked="false" Priority="63" Name="Medium Shading 1 Accent 5"/>
  <w:LsdException Locked="false" Priority="64" Name="Medium Shading 2 Accent 5"/>
  <w:LsdException Locked="false" Priority="65" Name="Medium List 1 Accent 5"/>
  <w:LsdException Locked="false" Priority="66" Name="Medium List 2 Accent 5"/>
  <w:LsdException Locked="false" Priority="67" Name="Medium Grid 1 Accent 5"/>
  <w:LsdException Locked="false" Priority="68" Name="Medium Grid 2 Accent 5"/>
  <w:LsdException Locked="false" Priority="69" Name="Medium Grid 3 Accent 5"/>
  <w:LsdException Locked="false" Priority="70" Name="Dark List Accent 5"/>
  <w:LsdException Locked="false" Priority="71" Name="Colorful Shading Accent 5"/>
  <w:LsdException Locked="false" Priority="72" Name="Colorful List Accent 5"/>
  <w:LsdException Locked="false" Priority="73" Name="Colorful Grid Accent 5"/>
  <w:LsdException Locked="false" Priority="60" Name="Light Shading Accent 6"/>
  <w:LsdException Locked="false" Priority="61" Name="Light List Accent 6"/>
  <w:LsdException Locked="false" Priority="62" Name="Light Grid Accent 6"/>
  <w:LsdException Locked="false" Priority="63" Name="Medium Shading 1 Accent 6"/>
  <w:LsdException Locked="false" Priority="64" Name="Medium Shading 2 Accent 6"/>
  <w:LsdException Locked="false" Priority="65" Name="Medium List 1 Accent 6"/>
  <w:LsdException Locked="false" Priority="66" Name="Medium List 2 Accent 6"/>
  <w:LsdException Locked="false" Priority="67" Name="Medium Grid 1 Accent 6"/>
  <w:LsdException Locked="false" Priority="68" Name="Medium Grid 2 Accent 6"/>
  <w:LsdException Locked="false" Priority="69" Name="Medium Grid 3 Accent 6"/>
  <w:LsdException Locked="false" Priority="70" Name="Dark List Accent 6"/>
  <w:LsdException Locked="false" Priority="71" Name="Colorful Shading Accent 6"/>
  <w:LsdException Locked="false" Priority="72" Name="Colorful List Accent 6"/>
  <w:LsdException Locked="false" Priority="73" Name="Colorful Grid Accent 6"/>
  <w:LsdException Locked="false" Priority="19" QFormat="true"
   Name="Subtle Emphasis"/>
  <w:LsdException Locked="false" Priority="21" QFormat="true"
   Name="Intense Emphasis"/>
  <w:LsdException Locked="false" Priority="31" QFormat="true"
   Name="Subtle Reference"/>
  <w:LsdException Locked="false" Priority="32" QFormat="true"
   Name="Intense Reference"/>
  <w:LsdException Locked="false" Priority="33" QFormat="true" Name="Book Title"/>
  <w:LsdException Locked="false" Priority="37" SemiHidden="true"
   UnhideWhenUsed="true" Name="Bibliography"/>
  <w:LsdException Locked="false" Priority="39" SemiHidden="true"
   UnhideWhenUsed="true" QFormat="true" Name="TOC Heading"/>
  <w:LsdException Locked="false" Priority="41" Name="Plain Table 1"/>
  <w:LsdException Locked="false" Priority="42" Name="Plain Table 2"/>
  <w:LsdException Locked="false" Priority="43" Name="Plain Table 3"/>
  <w:LsdException Locked="false" Priority="44" Name="Plain Table 4"/>
  <w:LsdException Locked="false" Priority="45" Name="Plain Table 5"/>
  <w:LsdException Locked="false" Priority="40" Name="Grid Table Light"/>
  <w:LsdException Locked="false" Priority="46" Name="Grid Table 1 Light"/>
  <w:LsdException Locked="false" Priority="47" Name="Grid Table 2"/>
  <w:LsdException Locked="false" Priority="48" Name="Grid Table 3"/>
  <w:LsdException Locked="false" Priority="49" Name="Grid Table 4"/>
  <w:LsdException Locked="false" Priority="50" Name="Grid Table 5 Dark"/>
  <w:LsdException Locked="false" Priority="51" Name="Grid Table 6 Colorful"/>
  <w:LsdException Locked="false" Priority="52" Name="Grid Table 7 Colorful"/>
  <w:LsdException Locked="false" Priority="46"
   Name="Grid Table 1 Light Accent 1"/>
  <w:LsdException Locked="false" Priority="47" Name="Grid Table 2 Accent 1"/>
  <w:LsdException Locked="false" Priority="48" Name="Grid Table 3 Accent 1"/>
  <w:LsdException Locked="false" Priority="49" Name="Grid Table 4 Accent 1"/>
  <w:LsdException Locked="false" Priority="50" Name="Grid Table 5 Dark Accent 1"/>
  <w:LsdException Locked="false" Priority="51"
   Name="Grid Table 6 Colorful Accent 1"/>
  <w:LsdException Locked="false" Priority="52"
   Name="Grid Table 7 Colorful Accent 1"/>
  <w:LsdException Locked="false" Priority="46"
   Name="Grid Table 1 Light Accent 2"/>
  <w:LsdException Locked="false" Priority="47" Name="Grid Table 2 Accent 2"/>
  <w:LsdException Locked="false" Priority="48" Name="Grid Table 3 Accent 2"/>
  <w:LsdException Locked="false" Priority="49" Name="Grid Table 4 Accent 2"/>
  <w:LsdException Locked="false" Priority="50" Name="Grid Table 5 Dark Accent 2"/>
  <w:LsdException Locked="false" Priority="51"
   Name="Grid Table 6 Colorful Accent 2"/>
  <w:LsdException Locked="false" Priority="52"
   Name="Grid Table 7 Colorful Accent 2"/>
  <w:LsdException Locked="false" Priority="46"
   Name="Grid Table 1 Light Accent 3"/>
  <w:LsdException Locked="false" Priority="47" Name="Grid Table 2 Accent 3"/>
  <w:LsdException Locked="false" Priority="48" Name="Grid Table 3 Accent 3"/>
  <w:LsdException Locked="false" Priority="49" Name="Grid Table 4 Accent 3"/>
  <w:LsdException Locked="false" Priority="50" Name="Grid Table 5 Dark Accent 3"/>
  <w:LsdException Locked="false" Priority="51"
   Name="Grid Table 6 Colorful Accent 3"/>
  <w:LsdException Locked="false" Priority="52"
   Name="Grid Table 7 Colorful Accent 3"/>
  <w:LsdException Locked="false" Priority="46"
   Name="Grid Table 1 Light Accent 4"/>
  <w:LsdException Locked="false" Priority="47" Name="Grid Table 2 Accent 4"/>
  <w:LsdException Locked="false" Priority="48" Name="Grid Table 3 Accent 4"/>
  <w:LsdException Locked="false" Priority="49" Name="Grid Table 4 Accent 4"/>
  <w:LsdException Locked="false" Priority="50" Name="Grid Table 5 Dark Accent 4"/>
  <w:LsdException Locked="false" Priority="51"
   Name="Grid Table 6 Colorful Accent 4"/>
  <w:LsdException Locked="false" Priority="52"
   Name="Grid Table 7 Colorful Accent 4"/>
  <w:LsdException Locked="false" Priority="46"
   Name="Grid Table 1 Light Accent 5"/>
  <w:LsdException Locked="false" Priority="47" Name="Grid Table 2 Accent 5"/>
  <w:LsdException Locked="false" Priority="48" Name="Grid Table 3 Accent 5"/>
  <w:LsdException Locked="false" Priority="49" Name="Grid Table 4 Accent 5"/>
  <w:LsdException Locked="false" Priority="50" Name="Grid Table 5 Dark Accent 5"/>
  <w:LsdException Locked="false" Priority="51"
   Name="Grid Table 6 Colorful Accent 5"/>
  <w:LsdException Locked="false" Priority="52"
   Name="Grid Table 7 Colorful Accent 5"/>
  <w:LsdException Locked="false" Priority="46"
   Name="Grid Table 1 Light Accent 6"/>
  <w:LsdException Locked="false" Priority="47" Name="Grid Table 2 Accent 6"/>
  <w:LsdException Locked="false" Priority="48" Name="Grid Table 3 Accent 6"/>
  <w:LsdException Locked="false" Priority="49" Name="Grid Table 4 Accent 6"/>
  <w:LsdException Locked="false" Priority="50" Name="Grid Table 5 Dark Accent 6"/>
  <w:LsdException Locked="false" Priority="51"
   Name="Grid Table 6 Colorful Accent 6"/>
  <w:LsdException Locked="false" Priority="52"
   Name="Grid Table 7 Colorful Accent 6"/>
  <w:LsdException Locked="false" Priority="46" Name="List Table 1 Light"/>
  <w:LsdException Locked="false" Priority="47" Name="List Table 2"/>
  <w:LsdException Locked="false" Priority="48" Name="List Table 3"/>
  <w:LsdException Locked="false" Priority="49" Name="List Table 4"/>
  <w:LsdException Locked="false" Priority="50" Name="List Table 5 Dark"/>
  <w:LsdException Locked="false" Priority="51" Name="List Table 6 Colorful"/>
  <w:LsdException Locked="false" Priority="52" Name="List Table 7 Colorful"/>
  <w:LsdException Locked="false" Priority="46"
   Name="List Table 1 Light Accent 1"/>
  <w:LsdException Locked="false" Priority="47" Name="List Table 2 Accent 1"/>
  <w:LsdException Locked="false" Priority="48" Name="List Table 3 Accent 1"/>
  <w:LsdException Locked="false" Priority="49" Name="List Table 4 Accent 1"/>
  <w:LsdException Locked="false" Priority="50" Name="List Table 5 Dark Accent 1"/>
  <w:LsdException Locked="false" Priority="51"
   Name="List Table 6 Colorful Accent 1"/>
  <w:LsdException Locked="false" Priority="52"
   Name="List Table 7 Colorful Accent 1"/>
  <w:LsdException Locked="false" Priority="46"
   Name="List Table 1 Light Accent 2"/>
  <w:LsdException Locked="false" Priority="47" Name="List Table 2 Accent 2"/>
  <w:LsdException Locked="false" Priority="48" Name="List Table 3 Accent 2"/>
  <w:LsdException Locked="false" Priority="49" Name="List Table 4 Accent 2"/>
  <w:LsdException Locked="false" Priority="50" Name="List Table 5 Dark Accent 2"/>
  <w:LsdException Locked="false" Priority="51"
   Name="List Table 6 Colorful Accent 2"/>
  <w:LsdException Locked="false" Priority="52"
   Name="List Table 7 Colorful Accent 2"/>
  <w:LsdException Locked="false" Priority="46"
   Name="List Table 1 Light Accent 3"/>
  <w:LsdException Locked="false" Priority="47" Name="List Table 2 Accent 3"/>
  <w:LsdException Locked="false" Priority="48" Name="List Table 3 Accent 3"/>
  <w:LsdException Locked="false" Priority="49" Name="List Table 4 Accent 3"/>
  <w:LsdException Locked="false" Priority="50" Name="List Table 5 Dark Accent 3"/>
  <w:LsdException Locked="false" Priority="51"
   Name="List Table 6 Colorful Accent 3"/>
  <w:LsdException Locked="false" Priority="52"
   Name="List Table 7 Colorful Accent 3"/>
  <w:LsdException Locked="false" Priority="46"
   Name="List Table 1 Light Accent 4"/>
  <w:LsdException Locked="false" Priority="47" Name="List Table 2 Accent 4"/>
  <w:LsdException Locked="false" Priority="48" Name="List Table 3 Accent 4"/>
  <w:LsdException Locked="false" Priority="49" Name="List Table 4 Accent 4"/>
  <w:LsdException Locked="false" Priority="50" Name="List Table 5 Dark Accent 4"/>
  <w:LsdException Locked="false" Priority="51"
   Name="List Table 6 Colorful Accent 4"/>
  <w:LsdException Locked="false" Priority="52"
   Name="List Table 7 Colorful Accent 4"/>
  <w:LsdException Locked="false" Priority="46"
   Name="List Table 1 Light Accent 5"/>
  <w:LsdException Locked="false" Priority="47" Name="List Table 2 Accent 5"/>
  <w:LsdException Locked="false" Priority="48" Name="List Table 3 Accent 5"/>
  <w:LsdException Locked="false" Priority="49" Name="List Table 4 Accent 5"/>
  <w:LsdException Locked="false" Priority="50" Name="List Table 5 Dark Accent 5"/>
  <w:LsdException Locked="false" Priority="51"
   Name="List Table 6 Colorful Accent 5"/>
  <w:LsdException Locked="false" Priority="52"
   Name="List Table 7 Colorful Accent 5"/>
  <w:LsdException Locked="false" Priority="46"
   Name="List Table 1 Light Accent 6"/>
  <w:LsdException Locked="false" Priority="47" Name="List Table 2 Accent 6"/>
  <w:LsdException Locked="false" Priority="48" Name="List Table 3 Accent 6"/>
  <w:LsdException Locked="false" Priority="49" Name="List Table 4 Accent 6"/>
  <w:LsdException Locked="false" Priority="50" Name="List Table 5 Dark Accent 6"/>
  <w:LsdException Locked="false" Priority="51"
   Name="List Table 6 Colorful Accent 6"/>
  <w:LsdException Locked="false" Priority="52"
   Name="List Table 7 Colorful Accent 6"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Mention"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Smart Hyperlink"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Hashtag"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Unresolved Mention"/>
 </w:LatentStyles>
</xml><![endif]-->

<!--[if gte mso 10]>
<style>
 /* Style Definitions */
 table.MsoNormalTable
	{mso-style-name:"Table Normal";
	mso-tstyle-rowband-size:0;
	mso-tstyle-colband-size:0;
	mso-style-noshow:yes;
	mso-style-priority:99;
	mso-style-parent:"";
	mso-padding-alt:0in 5.4pt 0in 5.4pt;
	mso-para-margin-top:0in;
	mso-para-margin-right:0in;
	mso-para-margin-bottom:8.0pt;
	mso-para-margin-left:0in;
	line-height:107%;
	mso-pagination:widow-orphan;
	font-size:11.0pt;
	font-family:"Calibri",sans-serif;
	mso-ascii-font-family:Calibri;
	mso-ascii-theme-font:minor-latin;
	mso-hansi-font-family:Calibri;
	mso-hansi-theme-font:minor-latin;
	mso-bidi-font-family:"Times New Roman";
	mso-bidi-theme-font:minor-bidi;}
</style>
<![endif]-->
</head>

<body lang=EN-US style='tab-interval:.5in'>
<!--StartFragment-->


Term| Definition
-- | --
User | Individuals   who use and interact with the application for various purposes.
Actor | Any entity,   including users or other software systems, that interacts with the primary   system.
Object   Detection | A   computer vision technique that enables systems to identify objects in digital   images, videos, and visual inputs.
Computer   Vision | A   subfield of Artificial Intelligence focused on making systems see and   recognize objects using visual inputs.
YOLO   Models | YOLO   Models are a type of object detection algorithm used in computer vision.
Javascript | A   scripting language commonly used to enhance the interactivity and   functionality of web pages.
SvelteJS | A   JavaScript framework used to build user interfaces.
Kotlin | A programming   language often used for developing Android applications.
Python | A versatile programming language widely used for   various applications.



<!--EndFragment-->
</body>

</html>


                                                                                                                       

## 2.2. User Characteristics

Understanding the diverse characteristics of the intended user groups for the Insightio platform is paramount for designing an interface and functionalities that align with their needs and capabilities. The following user categories are suggested to represent a varied user base:

* 	Business Owners and Administrators: Business owners and administrators exhibit diverse educational backgrounds, ranging from business management to technical expertise. With substantial industry experience, their focus is on strategic decision-making. Their moderate to high technical proficiency enables them to comprehend the business implications of technical features.

* 	Operations Managers: Operations managers bring varied educational backgrounds, including operations management and technology. With substantial experience in day-to-day operations management, they possess moderate technical proficiency and are comfortable with the operational aspects of the platform.

* 	Security Personnel: Security personnel encompass diverse educational backgrounds, emphasizing security and emergency management. With substantial experience in security operations, they exhibit moderate to high technical proficiency, particularly in using real-time tracking features.

* 	Data Analysts: Data analysts typically hold degrees in data science, statistics, or related fields. With a strong analytical background and experience in interpreting statistical visualizations, they demonstrate high technical proficiency for in-depth data analysis.

* 	General Users: General users have varied educational backgrounds, including non-technical fields. With limited to moderate experience in data analysis tools, they exhibit limited technical proficiency and prefer user-friendly interfaces.

* 	Technical Support Staff: Technical support staff possess technical degrees or certifications related to IT support. With extensive experience in providing technical support, they have high technical proficiency and are capable of troubleshooting and resolving technical issues.

## 2.3. Overview of Functional Requirements

With solutions for crowd and object monitoring, Insightio is a strong platform that meets the counting and tracking needs of businesses. 
The technical backbone of the platform is composed of a server with that directly communicates with an object tracking software.

### 2.3.1. Designing User Interfaces:

* 	Account Creation: Simplified procedure for opening an account.
* 	License Procurement: Secure and efficient commercial license acquisition.       
* 	Camera Setup: Tracking zones and object classes are intuitively configured.
* 	Statistics Access: User-friendly presentation of statistical data through charts.

### 2.3.2. Overview of Functional Requirements:

* 	User authentication: Strong security to allow users to log in.
* 	Email Verification: Safely validate user accounts' emails.
* 	License management is the effective administration of business licenses.
* 	Camera Configuration: An easy-to-use configuration for both object tracking and cameras.
* 	Zone Definition: Creating polygonal zones for accurate tracking.
* 	Object Counting and Tracking: Reliable tracking is achieved with server-side scripts.
* 	Data processing: Optimized server-side operations to ensure effective data transfer.
* 	Object count statistics are visualized statistically using dynamic charts.
* 	User Password Reset: Safe methods for changing passwords.
* 	Error handling and logging: all-inclusive troubleshooting systems.



## 2.4. General Constraints and Assumptions

Insightio operates within a framework of constraints and assumptions that influence its functionality and user interactions. Understanding these factors is crucial for a comprehensive perspective on the platform's capabilities.
                                                                                                                            
### 2.4.1. Constraints

* 	Technology Compatibility: Supervision and YOLO models are integrated with Javascript, SvelteJS, Kotlin, and Python to form the foundation of Insightio. The compatibility of these technologies may impose limitations or restrictions that could affect the platform's functionality.

* 	Network Dependency: In order to ensure smooth data transfer between the server and frontend, the platform relies on a dependable network connection. The processing and visualization of data in real time may be impacted by any network connectivity issues or disruptions.

* 	User Compliance: It is anticipated that users will abide by license agreements and system guidelines. Access to specific features or services may be restricted in the event of non-compliance.

* 	Security Regulations: User authentication, data transmission, and system integrity all depend on adherence to security measures. Violating security protocols may compromise user data integrity and confidentiality.

### 2.4.2. Assumptions

* 	User Environment: It is anticipated that users will use common web browsers with JavaScript enabled to access Insightio. Any modifications to this assumed user environment could have an effect on the platform's usability and functionality.

* 	Email Reliability: Users' access to a dependable email service is assumed by the email verification process. Email delivery issues or delays might cause problems with the registration and verification procedures.

* 	Camera Functionality: Insightio makes the assumption that the platform's cameras are operational and able to take the desired pictures. Accurate object counting and tracking may be impacted by any hardware issues or camera capacity restrictions.

* 	Server Reliability: The platform counts on the client-side scripts that track and count objects to run consistently and dependably. Real-time tracking and data processing may be momentarily hampered by server outages or performance problems.

* 	Data Integrity: The accuracy and integrity of the data depends on the cameras being configured correctly and the object counting algorithms operating as meant. Inconsistencies in statistical visualization can result from deviations.

* 	Legal Compliance: It is expected of users to follow the laws governing the use of recording devices and the privacy of personal information. Legal violations and illegal use of the platform might be outside of Insightio's responsibility.
 
## 3. Specific Requirements

Insightio is a comprehensive platform designed to address the counting and tracking needs of businesses, offering solutions for both crowd and object monitoring. This section outlines the specific requirements that govern the functionality and user interface of the Insightio platform. The following subsections detail the interface requirements and provide a comprehensive description of the functional and non-functional requirements, each formulated to be precise, testable, and directly aligned with the project's objectives.

### 3.1. Interface Requirements

The interface of Insightio is designed to provide an intuitive and user-friendly experience for businesses seeking crowd and object counting solutions. The specifications for the user interface, such as account setup, camera configuration, and statistical data access, are described in this section.

#### 3.1.1. Account Creation

•	The system shall provide a user registration page with fields for username, email, and password.
•	System must allow passwords to be at least 8 characters long and to include at least one uppercase, one lowercase, one special character and one number.
•	Upon successful registration, the system shall send a confirmation email to the provided email address for account verification.
•	The user interface shall include a login page with fields for username and password.
•	Users shall have the option to reset their password via a 'Forgot Password' link on the login page.

#### 3.1.2. License Procurement

•	After successful login, users shall be able to access a section for procuring a commercial license.
•	The license procurement process shall guide users through selecting the appropriate licensing options and making the necessary payments securely.

#### 3.1.3. Camera Setup

•	The system shall provide a dashboard for users to add and configure cameras.
•	Users shall be able to specify the class of objects they intend to track for each camera.
•	Optionally, users may define polygonal zones on camera images to restrict counting to specific areas.

#### 3.1.4. Statistics Access

•	Upon successful camera configuration, users shall have access to statistical information related to the tracked subject such as average population, rush and non-peek hours.
•	The platform shall offer an intuitive interface for users to view and interact with the generated charts and plots.

### 3.2. Detailed Description of Functional Requirements

The particular functional requirements that specify how the Insightio platform behaves are described in this section. Each functional requirement listed here is designed with the ideas of precision and testability in mind.

#### 3.2.1. User Authentication

•	The system shall authenticate users based on their provided username and password.
•	System must log every login attempt for observability and reliability.
•	Failed login attempts shall trigger appropriate error messages for incorrect credentials.
•	Successful authentication shall grant users access to their personalized dashboard.

#### 3.2.2. Email Verification

•	Upon successful registration, the system shall send a verification email to the provided address.
•	Users must confirm their registration by clicking the verification link within the email.

#### 3.2.3. License Management

•	Users shall be able to select and purchase a suitable commercial license from the available options.
•	The system shall generate and associate a unique license key with each purchased license.

#### 3.2.4. Camera Configuration

•	Users shall be able to add new cameras to their account, providing necessary details such as camera name and IP address.
•	For each camera, users shall be able to specify the class of objects they wish to track.

#### 3.2.5. Zone Definition

•	Optionally, users may define polygonal zones on camera images to restrict counting to particular areas of interest.
•	The system shall provide an intuitive interface for users to draw and modify these zones.

#### 3.2.6. Object Counting and Tracking

•	Once cameras are configured, a server-side script shall execute to perform object counting and tracking.
•	The script shall run concurrently for each active camera, relaying gathered information to the server.

#### 3.2.7. Data Processing

•	The server shall process the received data from active cameras for transmission to the platform's frontend.
•	Data processing shall include aggregation and formatting of object count information.

#### 3.2.8. Statistical Visualization

•	The platform shall generate charts and plots based on the received object count data.
•	Users shall have the ability to select specific time periods (day, week, month, year, etc.) for visualization.

#### 3.2.9. User Password Reset

•	The system shall allow users to reset their password by providing their registered email address.
•	A password reset link shall be sent to the user's email for security verification.

#### 3.2.10. Error Handling and Logging

•	The platform shall implement robust error handling mechanisms to gracefully manage unexpected events.
•	Detailed logs shall be maintained to track system behavior and aid in debugging processes.

### 3.3. Detailed Description of Non-Functional Requirements

This section outlines the non-functional requirements essential for the effective
implementation and performance of Insightio. Non-functional requirements encompass aspects such
as system reliability, performance, security, and user experience. The specifications in this section
provide a foundation for evaluating and ensuring the overall quality and effectiveness of the Insightio
platform.

#### 3.3.1. Security

* 	The system must guarantee data transmission that is both secure and protected from threats.
* 	The system must protect user data privacy and forbid unauthorized access.
* 	The platform should have multi-factored authentication such as email verification to improve
security.
* 	Logs should be used to monitor actions of users, system events and modifications, ensuring
auditing.

#### 3.3.2. Performance

* 	The system must operate efficiently with little lag time at 30 ms maximum.
* 	Response times for tracking should not vary by more than 20% during peak and off-peak hours.

#### 3.3.3. Fault Tolerance

* 	The system should include redundancy planning to make sure backup systems to take over in
cases where core components break down.
* 	Services must be designed to be isolated from each other, preventing the spread of faults and
impacting functionality of other components.

#### 3.3.4. Maintainability

* 	The system should evolve to meet the changing needs such as the subject being tracked.
* 	The system should be able to scale horizontally to work with an increasing number of cameras
and users.
* 	Software should be designed such that it optimizes utilization of resources such as CPU load
and memory consumption to ensure efficient performance.
* 	Software should be able to integrate with other components such as third party tools.

#### 3.3.5. Internationalization and Localization

* 	The system should be easily adaptable to different languages and cultural preferences in cases
where in the future, users of different regions can benefit from the usage of the application.

#### 3.3.6. Server System Capacity

* 	The server infrastructure, including CPU, GPU and storage, must be capable of handling the
computational load generated by real-time tracking and data processing.

#### 3.3.7. Connection
* 	Connection must remain continuous with cameras to ensure real-time tracking, it should
automatically attempt to reconnect in cases where connection is lost. 

#### 3.3.8. Usability

* 	User interfaces must be designed such that it’s easy to use, accessible and consistent by users.
Software should be tested thoroughly in order to ensure user experience is seamless and useful.

#### 3.3.9. Documentation

* 	Documentation should be provided to end users demonstrating the usage and the benefits of
the system.
* 	Technical documentation should also be included for developers such as API documentation.

#### 3.3.10. Data Accuracy

* 	The tracking algorithm must have an accuracy rate of at least 90%, and statistical reports
created by the system should include precise and up-to-date information.

## 4. UML - Use Cases

Use cases in Insightio represent essential functionalities that cater to the diverse needs of its users. Each use case encapsulates a specific interaction scenario within the platform, contributing to its overall functionality.

### 4.1. INS-UC-001: Dashboard Integration
 
![ui drawio](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Insightio/assets/120946670/c0e39b0b-a2ae-43b5-9742-7b39b525b821)



Use Case Name: INS-UC-001

Related Use Cases: INS-UC-005

Actors: User, System Server

Description: 
Utilizing the Insightio platform enables seamless crowd and object counting, providing businesses with valuable statistics and insights. The process begins with creating an account and obtaining a commercial license. After registration, businesses configure cameras and optionally define restricted counting areas. Insightio then takes control of real-time counting and tracking. 

The platform offers a user-friendly interface, providing access to comprehensive statistics and presenting graphs and drawings based on the user-defined time intervals. This allows businesses to make data-driven decisions, optimize operations, and gain effective insights into object counts within their operational environments.

Preconditions:

•	User must have internet connection

•	User must have an account and must login

Postconditions: -

Main Flow for INS-UC-001:

1.	The user logs into the Insightio platform with valid credentials.
2.	The system authenticates the user successfully.
3.	After successful authentication, the system displays the user dashboard.
4.	The user navigates to the statistics section through user interface.
5.	The system retrieves statistical data based on the configured cameras and tracking settings.
6.	The retrieved data is presented to the user through visualizations such as charts and plots.

Alternate Flow for INS-UC-001:

2.a. If the user fails to authenticate, an error message is displayed, and feedback is provided to try logging in again.

4.a. If the user encounters issues executing functions in the user panel due to internet or system problems, they receive an error message. 


### 4.2. INS-UC-002: Server-Client Communication

<p align="center">
<img src="https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Insightio/assets/100304047/0e6e939a-e460-4d99-9418-e310c7d356a9">
</p>

Use Case Name: INS-UC-002

Related Use Cases: INS-UC-003

Actors: Target Counter Software, Database, UI

Description: In this use case, the process begins with the user configuring the camera
through the interface, followed by the verification of the camera device URL, which is
then sent to the tracker software for object detection and tracking. The tracker
software reports the total target count within the designated time frame, and this data
is subsequently inserted or updated in the database for continuous monitoring. In the
event of potential errors, the system is equipped to handle them effectively. If the
camera device URL cannot be verified, an error is promptly returned to the user
interface, ensuring transparency about the issue. Similarly, if the tracker software fails
to send data, the server patiently waits until new data is received, preventing data
loss. Additionally, in cases where data transmission encounters errors, the system
ensures proper error handling by returning an error message to the user interface.
These error-handling mechanisms contribute to the overall reliability and resilience of
the target counting system, ensuring a smooth user experience.

Preconditions:

* 	Stable connection to a valid camera device.
* 	Stable connection to database service.

Postconditions:

* 	Tracking target counts in the database are updated.
* 	Alternatively, if update/insertion fails, the server waits until tracker software
sends new data in the next time frame.

Main Flow for INS-UC-002:

1. 	Camera configuration is received from the user interface.
2. 	Camera device URL is verified and sent to the tracker software.
3. 	Tracker software performs object detection and tracking.
4. 	In a given time frame, tracker software sends total target count at the end of
that time frame.
5. 	Data is received from the tracker software and is inserted or updated in the
database.
6. 	The same is done for the following time frame(s).
7. 	When the user asks to see target count data, count data is transmitted to the
user interface.

Alternative Flow for INS-UC-002:

2.a. 	If camera device cannot be verified with the provided URL, an error is returned to the user interface.
4.a. 	If the tracker software fails to send the data, the server waits until new data
is received.
7.a. 	Should data transmission fail, an error is returned to the user interface.

### 4.3. INS-UC-003: AI-Driven Object Tracking

![useCase_final](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Insightio/assets/76682352/2690edd0-e9b3-4875-aa38-a7f54deab615)

Use Case Name: INS-UC-003

Related Use Cases: INS-UC-005

Actors: User, System Server

Description: In the Insightio platform workflow, the process typically unfolds with the retrieval of essential information and configurations before delving into data processing and analysis. Users initiate the setup by obtaining the camera URL, ensuring the system is connected to the relevant video source. Following this, users acquire knowledge about the available object classes, allowing them to tailor the system's tracking capabilities to their specific needs. Subsequently, users may define polygonal zones on camera images, concentrating counting efforts on specific regions of interest. Once the preliminary configurations are in place, the system proceeds to process data, involving the establishment of connections, application of advanced AI algorithms for object recognition and tracking, and the periodic update of counters when trackers are identified. This structured sequence ensures that the Insightio platform is optimally configured to efficiently count and track objects based on user-specified criteria.

Preconditions:

* 	The user is logged into the Insightio platform.
* 	The user has navigated to the camera setup and configuration section.

Postconditions:

* 	The camera is successfully configured with the provided settings.
* 	The system is connected to the specified video source.
* 	Object classes are identified and available for tracking.
* 	Polygonal zones, if defined, are established on the camera images.
* 	The system is ready for data processing and analysis.

Main Flow for INS-UC-003:
 
1.	User provides the camera URL to ensure system connectivity.
2.	User acquires information about available object classes.
3.	User defines polygonal zones on camera images for concentrated counting efforts.
4.	User reviews and confirms the preliminary configurations.
5.	The system processes data by establishing connections, applying AI algorithms, and initiating the periodic update of counters when trackers are identified.

Alternative Flow for INS-UC-003:

5.a. If there is an issue establishing connections or applying AI algorithms, the system returns an error message, and the user interface displays the error to the user.
 
### 4.4. INS-UC-004: User Account Creation

<p align="center">
<img src="https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Insightio/assets/116788234/8133af89-b259-4d40-855c-215f8c07e6e4">
</p>

Use Case Name: INS-UC-004

Related Use Cases: -

Actors: User, System Server

Description: The procedure through which a user creates an account on the Insightio platform is represented by this use case. It includes necessary actions like supplying an email address, generating a username, and establishing a strong password. Furthermore, users can extend this process by obtaining a license during account creation, for personal or enterprise use. A distinct license key produced by the system server is associated with the license procurement process.                                                                                      

Preconditions:

* 	The user has access to the Insightio website.
* 	The user has a stable internet connection.
* 	The user has not created an account on Insightio with the provided email address.

Postconditions:

* 	The user has successfully created an account on Insightio.
* 	If selected, the user has procured a license during the account creation process.
* 	If a license was procured, the system has associated a unique license key with the user’s account.

Main Flow for INS-UC-004:
 
1.	The user initiates the account creation process by visiting the Insightio website.
2.	The system prompts the user to enter their email address, desired username, and a secure password.
3.	Upon successful submission, the system verifies the provided information and creates a new user account.
4.	Optionally, the user may choose to extend the account creation process by selecting either an enterprise or personal license procurement.
5.	If the user selects a license, the system guides them through the license procurement process, associating a unique license key generated by the system server with the user's account.

Alternative Flow for INS-UC-004:

4.a. If there is an issue during the license procurement process (e.g., payment failure), the system provides appropriate error messages.

### 4.5. INS-UC-005: Camera Configuration

<p align="center">
<img src="https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Insightio/assets/72575433/5558ac5f-e93a-4b23-bdc1-ff3056d9e366">
</p>

Use Case Name: INS-UC-005

Related Use Cases: -

Actors: User, System Server, Target Counter Software

Description: To initiate the recording of target counts, users must configure a camera through the platform interface. This setup involves assigning a name to the camera, specifying the URL of the camera device, and choosing target class(es) to inform the counting software about what to track. Optionally, at this stage, users can also estab-lish capture zones known as polygon zones, concentrating counting efforts on specif-ic regions within the camera feed. Users also have the option to choose or exclude statistical charts displaying the desired data from the captured camera feed. After completing the configuration, the camera settings are transmitted to the server for distribution to the counting software.

Preconditions:

•	User logged into the system.
•	User navigated to the camera configuration page.

Postconditions:

•	A new camera is accepted as a data source or a an existing camera is given new targets.
•	Alternatively, if provided device URL is invalid, camera configuration inser-tion or update fails.

 
Main Flow for INS-UC-005: 

1.	User specifies a camera name and provides the device URL.
2.	User chooses target class(es) for tracking.
3.	User optionally configures capture zones within the camera feed.
4.	User optionally customizes statistical charts for desired data display.
5.	User reviews and confirms the camera settings.
6.	User transmits the configured settings to the server.
7.	The server distributes the settings to the counting software.
8.	Server confirms validity of device URL.
9.	Counting software initiates recording based on the configured settings.

Alternative Flow for INS-UC-005:

 8.a.  If the server cannot confirm the provided device URL belongs to a valid camera device, server does not forward the settings to the tracking software and re-turns an error to the user interface which the interface then displays to the user.
 
## 5. DFDs Overview

The Data Flow Diagrams (DFDs) for Insightio offer a concise portrayal of the system's data interactions. At Level 0, key components of the ecosystem are highlighted. These entities form the foundational structure, showcasing the primary data flows between users, cameras, and the Insightio System. The DFDs collectively illustrate the initial data pathways and entities that shape the broader Insightio data ecosystem.

### 5.1. Level 0

In Level 0, the Data Flow Diagram (DFD) accentuates pivotal external factors and entities integral to the initial data exchanges. This delineation encapsulates the data transactions between the Insightio System and users, incorporating the camera devices they utilize. As illustrated in the diagram, Insightio assumes the role of an intermediary, managing and interpreting camera feeds to enhance user convenience.

<p align="center">
<img src="https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Insightio/assets/72575433/3fc03e96-28ca-464a-a95a-bac6833a4e80">
</p>

### 5.2. Level 1

Transitioning to Level 1, a more comprehensive exploration unveils specific processes and data stores, offering a detailed insight into the operations performed by the Insightio System. The diagram categorizes these operations into four main components: User Login/Signup, encompassing processes related to user account management; Camera Configuration and Target Selection, involving procedures for establishing camera connections and specifying demographic data targets; Data Processing, representing all processes related to extracting target demographics from camera feed frames; and Demographics Visualizations, consolidating processes designed to present demographic data to users through charts and plots.

<p align="center">
<img src="https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Insightio/assets/72575433/7bf38d29-89c6-4718-99e9-76f5c42d4e2f">
</p>

## 6. Conclusion
In summary, Insightio is a platform designed to meet businesses' crowd and object counting and tracking needs. This Software Requirements Specification (SRS) document provides an objective overview of the system's purpose, scope, and functional details.

The platform streamlines critical operations such user account creation, commercial license acquisition, camera setting, and statistical data access. It caters to a variety of user roles, including business owners, operations managers, security personnel, data analysts, general users, and technical support staff, with features tailored to their specific needs and technical competence.

The functional requirements emphasize clear and testable specifications and cover critical areas such as user authentication, license administration, camera setup, real-time tracking, and data processing. Security, performance, fault tolerance, maintainability, internationalization, server system capacity, connectivity, usability, documentation, and data accuracy are examples of non-functional requirements.

The use cases present practical situations exhibiting user interactions with the platform, hence assisting in a thorough knowledge of system functionality

In conclusion, Insightio is a comprehensive solution, and the requirements mentioned serve as a guide for the development process, ensuring the delivery of a secure, stable, and user-friendly platform. 
