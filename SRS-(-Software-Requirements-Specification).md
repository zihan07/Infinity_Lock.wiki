                                          Software Requirements Speciﬁcation 

                                                        for

                                            Lotus International University 

Prepared by

                                              Tanvir Hasan Prince 2111324642 
                                              Md. Yeasin 2021882642 
                                              Yeastic Hassan Zihan 2021328042 
                                              Iffaat Ara Mehnaz 2031340042 
                                              Md Zian Raian 2011394042
From

                                                  North South University
                                             Software Engineering (CSE - 327)




22 August 2023

Contents




Revision History. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 1

1 Introduction. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 
. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .2

1.1 Purpose . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .	. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .2

1.2 Intended Audience . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .	. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .2

1.3 Intended Use . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .	. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .2

 
1.4 Product Scope. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .	. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 3

1.5 Risk Deﬁnition. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .	. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 4
 

2 Overall Description. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .
. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .5

2.1 User Classes and Characteristics . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .	. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 5

2.2 User Needs . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .	. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 5

2.3 Operating Environment . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .	. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .6

2.4 Constraints . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .	. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .7

2.5 Assumptions . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .	. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .7

3 Requirements. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .8

3.1 Functional Requirements . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .	. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .8

3.2 Non Functional Requirements . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .	. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 14


<html xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:w="urn:schemas-microsoft-com:office:word"
xmlns:m="http://schemas.microsoft.com/office/2004/12/omml"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Word.Document>
<meta name=Generator content="Microsoft Word 15">
<meta name=Originator content="Microsoft Word 15">
<link rel=File-List
href="file:///C:/Users/yeast/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<link rel=themeData
href="file:///C:/Users/yeast/AppData/Local/Temp/msohtmlclip1/01/clip_themedata.thmx">
<link rel=colorSchemeMapping
href="file:///C:/Users/yeast/AppData/Local/Temp/msohtmlclip1/01/clip_colorschememapping.xml">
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
  <w:LidThemeAsian>X-NONE</w:LidThemeAsian>
  <w:LidThemeComplexScript>BN</w:LidThemeComplexScript>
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
   <w:UseFELayout/>
  </w:Compatibility>
  <w:DoNotOptimizeForBrowser/>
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
  LatentStyleCount="376">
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
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Smart Link"/>
 </w:LatentStyles>
</xml><![endif]-->
<style>
<!--
 /* Font Definitions */
 @font-face
	{font-family:Vrinda;
	panose-1:0 0 4 0 0 0 0 0 0 0;
	mso-font-charset:0;
	mso-generic-font-family:swiss;
	mso-font-pitch:variable;
	mso-font-signature:65539 0 0 0 1 0;}
@font-face
	{font-family:"Cambria Math";
	panose-1:2 4 5 3 5 4 6 3 2 4;
	mso-font-charset:0;
	mso-generic-font-family:roman;
	mso-font-pitch:variable;
	mso-font-signature:-536869121 1107305727 33554432 0 415 0;}
@font-face
	{font-family:Calibri;
	panose-1:2 15 5 2 2 2 4 3 2 4;
	mso-font-charset:0;
	mso-generic-font-family:swiss;
	mso-font-pitch:variable;
	mso-font-signature:-469750017 -1040178053 9 0 511 0;}
 /* Style Definitions */
 p.MsoNormal, li.MsoNormal, div.MsoNormal
	{mso-style-unhide:no;
	mso-style-qformat:yes;
	mso-style-parent:"";
	margin:0in;
	mso-pagination:widow-orphan;
	font-size:12.0pt;
	mso-bidi-font-size:15.0pt;
	font-family:"Calibri",sans-serif;
	mso-ascii-font-family:Calibri;
	mso-ascii-theme-font:minor-latin;
	mso-fareast-font-family:"Times New Roman";
	mso-fareast-theme-font:minor-fareast;
	mso-hansi-font-family:Calibri;
	mso-hansi-theme-font:minor-latin;
	mso-bidi-font-family:Vrinda;
	mso-ansi-language:#1000;
	mso-fareast-language:EN-GB;
	mso-bidi-language:BN;}
.MsoChpDefault
	{mso-style-type:export-only;
	mso-default-props:yes;
	font-size:12.0pt;
	mso-ansi-font-size:12.0pt;
	mso-bidi-font-size:15.0pt;
	font-family:"Calibri",sans-serif;
	mso-ascii-font-family:Calibri;
	mso-ascii-theme-font:minor-latin;
	mso-fareast-font-family:"Times New Roman";
	mso-fareast-theme-font:minor-fareast;
	mso-hansi-font-family:Calibri;
	mso-hansi-theme-font:minor-latin;
	mso-bidi-font-family:Vrinda;
	mso-bidi-theme-font:minor-bidi;
	mso-font-kerning:0pt;
	mso-ligatures:none;
	mso-ansi-language:#1000;
	mso-fareast-language:EN-GB;
	mso-bidi-language:BN;}
@page WordSection1
	{size:595.25pt 841.85pt;
	margin:33.35pt 42.5pt 56.7pt 59.5pt;
	mso-header-margin:.5in;
	mso-footer-margin:.5in;
	mso-paper-source:0;}
div.WordSection1
	{page:WordSection1;}
@page WordSection2
	{size:8.5in 11.0in;
	margin:1.0in 1.0in 1.0in 1.0in;
	mso-header-margin:.5in;
	mso-footer-margin:.5in;
	mso-paper-source:0;}
div.WordSection2
	{page:WordSection2;}
-->
</style>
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
	mso-para-margin:0in;
	mso-pagination:widow-orphan;
	font-size:12.0pt;
	mso-bidi-font-size:15.0pt;
	font-family:"Calibri",sans-serif;
	mso-ascii-font-family:Calibri;
	mso-ascii-theme-font:minor-latin;
	mso-hansi-font-family:Calibri;
	mso-hansi-theme-font:minor-latin;
	mso-bidi-font-family:Vrinda;
	mso-bidi-theme-font:minor-bidi;
	mso-ansi-language:#1000;
	mso-fareast-language:EN-GB;
	mso-bidi-language:BN;}
table.MsoTableGrid
	{mso-style-name:"Table Grid";
	mso-tstyle-rowband-size:0;
	mso-tstyle-colband-size:0;
	mso-style-priority:39;
	mso-style-unhide:no;
	border:solid windowtext 1.0pt;
	mso-border-alt:solid windowtext .5pt;
	mso-padding-alt:0in 5.4pt 0in 5.4pt;
	mso-border-insideh:.5pt solid windowtext;
	mso-border-insidev:.5pt solid windowtext;
	mso-para-margin:0in;
	mso-pagination:widow-orphan;
	font-size:12.0pt;
	mso-bidi-font-size:15.0pt;
	font-family:"Calibri",sans-serif;
	mso-ascii-font-family:Calibri;
	mso-ascii-theme-font:minor-latin;
	mso-hansi-font-family:Calibri;
	mso-hansi-theme-font:minor-latin;
	mso-bidi-font-family:Vrinda;
	mso-bidi-theme-font:minor-bidi;
	mso-ansi-language:#1000;
	mso-fareast-language:EN-GB;
	mso-bidi-language:BN;}
</style>
<![endif]-->
</head>

<body lang=EN-US style='tab-interval:.5in;word-wrap:break-word'>
<!--StartFragment-->

<div class=WordSection1>

<p class=MsoNormal style='margin-bottom:.9pt;line-height:11.0pt;mso-line-height-rule:
exactly'><span style='font-size:11.0pt;font-family:"Arial",sans-serif;
mso-fareast-font-family:Arial;mso-font-width:89%'><o:p>&nbsp;</o:p></span></p>

<p class=MsoNormal style='margin-right:-1.0pt'><span style='font-size:24.5pt;
font-family:"Arial",sans-serif;mso-fareast-font-family:Arial;color:black;
letter-spacing:.45pt;mso-font-width:108%'>R</span><span style='font-size:24.5pt;
font-family:"Arial",sans-serif;mso-fareast-font-family:Arial;color:black;
letter-spacing:.45pt;mso-font-width:86%'>e</span><span style='font-size:24.5pt;
font-family:"Arial",sans-serif;mso-fareast-font-family:Arial;color:black;
letter-spacing:.45pt;mso-font-width:112%'>v</span><span style='font-size:24.5pt;
font-family:"Arial",sans-serif;mso-fareast-font-family:Arial;color:black;
letter-spacing:.45pt'>i<span style='mso-font-width:84%'>s</span>i<span
style='mso-font-width:95%'>o</span><span style='mso-font-width:106%'>n</span></span><span
style='font-size:24.5pt;font-family:"Arial",sans-serif;mso-fareast-font-family:
Arial;color:black;letter-spacing:1.85pt'> </span><span style='font-size:24.5pt;
font-family:"Arial",sans-serif;mso-fareast-font-family:Arial;color:black;
letter-spacing:1.05pt;mso-font-width:115%'>H</span><span style='font-size:24.5pt;
font-family:"Arial",sans-serif;mso-fareast-font-family:Arial;color:black;
letter-spacing:1.05pt'>i<span style='mso-font-width:84%'>s</span>t<span
style='mso-font-width:95%'>o</span>r<span style='mso-font-width:112%'>y<o:p></o:p></span></span></p>

<p class=MsoNormal style='line-height:12.0pt;mso-line-height-rule:exactly'><span
style='mso-bidi-font-size:12.0pt;font-family:"Arial",sans-serif;mso-fareast-font-family:
Arial;letter-spacing:1.05pt;mso-font-width:112%'><o:p>&nbsp;</o:p></span></p>

<p class=MsoNormal style='line-height:12.0pt;mso-line-height-rule:exactly'><span
style='mso-bidi-font-size:12.0pt;font-family:"Arial",sans-serif;mso-fareast-font-family:
Arial;letter-spacing:1.05pt;mso-font-width:112%'><o:p>&nbsp;</o:p></span></p>

<p class=MsoNormal style='line-height:12.0pt;mso-line-height-rule:exactly'><span
style='mso-bidi-font-size:12.0pt;font-family:"Arial",sans-serif;mso-fareast-font-family:
Arial;letter-spacing:1.05pt;mso-font-width:112%'><o:p>&nbsp;</o:p></span></p>



Review | Date | Authors | Description
-- | -- | -- | --
1.1,1.2,1.3 | 22.08.23 | Md. Zian Raian |  
1.4,1.5 | 22.08.23 | Md. Yeasin |  
2.1,2.2 | 22.08.23 | Iffaat Ara Mehnaz |  
2.3,2.4,2.4 | 22.08.23 | Tanvir Hasan Prince |  
3.1,3.2 | 22.08.23 | Yeastic Hassan Zihan |  



</div>

<span style='font-size:12.0pt;mso-bidi-font-size:15.0pt;font-family:"Calibri",sans-serif;
mso-ascii-theme-font:minor-latin;mso-fareast-font-family:"Times New Roman";
mso-fareast-theme-font:minor-fareast;mso-hansi-theme-font:minor-latin;
mso-bidi-font-family:Vrinda;mso-ansi-language:#1000;mso-fareast-language:EN-GB;
mso-bidi-language:BN'><br clear=all style='page-break-before:always;mso-break-type:
section-break'>
</span><!--EndFragment-->
</body>

</html>

# Chapter 1

## Introduction

At present, especially after the pandemic, almost everything has been shifted to online as an alternative to offline services, including services such as online doctor consultations, online school portals, etc. Currently, the school operates only offline, so our task is to build a website ‘Mangrove International School Portal', where the teachers, students, and admin can actively interact and benefit from our innovative portal that aims to streamline communication, enhance collaboration, and improve efﬁciency within the school’s community.

### 1.1	Purpose

In today's digital age, it is imperative for educational institutions to embrace technology and provide an online platform for students, teachers, and admins to access information and resources. Mangrove International School currently provides offline in-person education we decided to work on an online website 'Mangrove International School Portal’ which offers convenience, transparency, and seamless integration of academic and administrative processes.


### 1.2	Intended Audience

* 	Students
* 	Teachers
* 	Administration

### 1.3	Intended Use

* 	**Students:**
Students can use this SRS to understand what this project is about and how to interact with the website and what features are available for them to use. As a student, their use is limited to viewing the assignments, their grades, their attendance, etc.
* 	**Teachers:**
Teachers can use this SRS to understand what this project is about and how to interact with the website and what features are available for them to use. A teacher, can upload assignments, post grades, take attendance of students, etc.
* 	**Admin:**
Admins can use this SRS to understand what their role in this project is. Their role will be assigning students and teachers to a classroom or removing students and teachers from a class.

### 1.4	Product Scope

The School Management System is a web-based application for education institutes to manage and simplify the basic needs of an institution. It will encompass a wide range of modules covering various institution aspects. It will be accessible to Students, Teachers also parents. The system will offer a user-friendly interface accessible through a web browser.

**Benefits:** 

1.	Efficient Administration work such as student enrolment, attendance tracking, and record management, will lead to enhanced productivity and reduced manual workload.
2.	It will improve communication such as students can check their class schedule and the academic calendar also upcoming events assignments and updates. Besides teachers and parents and student communication will improve through this.
3.	Hassle-free experience for both the students and for the teachers 
4.	Time and Resource Savings: Automating routine tasks will free up valuable time for teachers and staff to focus on core educational activities.
5.	Services through the website will give a unique experience to the institution
6.	Parental Access
7.	Data of everything will be stored there safely

**Objectives:**
  
1.	Ensure a seamless experience for the institution
2.	Efficient management
3.	User-friendly interface and stability

**Goals:**
     
1.	Provide educational institutions with a modern tool that sets them apart by offering advanced technology-driven services to students and parents.
2.	streamline administrative processes to improve efficiency, enabling educational staff to focus more on teaching and student development.
3.	 Build a scalable and adaptable system that can evolve with changing technological and educational landscape needs.

### 1.5	Risk Deﬁnition

1.	Project delays are brought on by the requirement to meet new rules or the need to modify the system to meet current regulations.
2.	Communication risks: These dangers may include miscommunication amongst team members or misconceptions between stakeholders.
3.	Poor System Performance: Poor system performance may impede smooth operations, resulting in user delays and annoyance.
4.	Technical risks: These dangers could include development delays brought on by unanticipated technical difficulties, including system compatibility issues or security flaws.


# Chapter 2


## Overall Description


We will create a website that provides very useful educational services to users who are basically students or teachers of this institution. It will be a common platform for service recipients (students or applicants) and service providers (teachers, administrators, registrars). We are mainly focused to make the process easier and very user-friendly. The website is accessible to users with disabilities, adhering to accessibility guidelines. The site can handle multiple users at the same time without losing its connecting server. 


### 2.1	User Classes and Characteristics

The SMS's main user categories are as follows:

Administrators at schools are in charge of system configuration, user administration, and general system oversight. Use the system to organize student data, attendance, grading, and communication, with teachers.

**Students:**  View timetables, access personal information, and interact with instructors.

**Teachers:**  Tracking of attendance, scheduling class or works, assigning works, communication, grading, resource access.


### 2.2	User Needs

**STUDENTS**

**Data:** Syllabus, assignments, and due dates are necessary for students to have access to in order to keep organized and on top of their studies.

**Timetables:** Accessible timetables help students organize their time by letting them know when and where their classes are.

**Grades and Academic Progress:** Students may monitor their performance and take preventative measures by having easy access to their grades, assignments, and academic progress.

**Contact:** Having a line of contact open with your lecturers makes it easier to get clarifications, ask questions, and participate in class discussions.

**Personal information:** Access to their own information, such as contact information and academic records, allows students to verify the accuracy of the information and make any modifications that are required.


**TEACHERS**

**Attendance tracking:** Teachers need a simple tool to mark and monitor students' attendance so they can spot trends and support interventions.

**Communication:** Communication is necessary for teachers to provide class updates, assignments, and comments to students, parents, and administrators.

**Resources access:** Teachers are better able to provide individualized assistance and support when they have access to student profiles, academic records, and performance data.

**Grading:** The system should make grading easier, enabling teachers to input and compute grades quickly and properly produce report cards.

**Scheduling class and work:** Teachers can better manage their class schedules and allot time for lesson planning and other work by using an easily understandable timetable.

**Assigning student work:** Course data, syllabus making, assignments, and due dates must be accessible to students in order for them to stay on track and organized.

**SCHOOL ADMINISTRATION**

**Efficient Management:** Administrators require a system that streamlines student enrollment, data entry, and record management, reducing manual paperwork and potential errors.

**Security and Privacy:** The system must ensure data security and adhere to privacy regulations when handling sensitive student and staff information.

**Data Analysis:** They need tools to analyze student performance, attendance trends, and other key metrics for informed decision-making.

**Resource Allocation:** Administrators seek features for managing classroom assignments, teacher schedules, and course offerings to optimize resource allocation.


### 2.3	Operating Environment

The operating environment for School Administration is as listed below:
* 	**Operating system:** Any kind of OS which supports browsing. 
* 	**Database:** SQL
* 	**User Interface (UI):** A user-friendly interface that is intuitive and easy to navigate for students, teachers, parents, and administrators. Consider responsive design principles to ensure the website works well on various devices. 


### 2.4	Constraints

* 	We have to develop the application in HTML, CSS, and JS language.
* 	The developed system must work in the client’s operating environment
* 	We have to finish the project within 2 months.  
* 	The website should be easy to navigate with an intuitive user interface.
* 	Ensure the website is accessible to users with disabilities, adhering to accessibility guidelines
* 	Implement robust security measures to protect sensitive data, including encryption and secure authentication.
* 	Design the system architecture to handle increasing numbers of users, data, and traffic.
* 	Optimize code and database queries to ensure smooth performance even under heavy loads.

### 2.5	Assumptions

* 	Users can read and write English.
* 	Users have devices that support internet service.
* 	Users have an internet connection.
* 	Users are familiar with web browsing and can interact with websites.
* 	Users are from that organization.


# Chapter 3

## Requirements


### 3.1	Functional Requirements

**1.      As a teacher,**

I want to easily record and manage student attendance,
So that I can keep accurate attendance records and identify any patterns of absenteeism.

**Confirmation:**

* 	When a user logs in to the school management system website as a teacher, the user should be directed to the personalized dashboard.
* 	On the dashboard, there should be a prominent "Attendance" section where users can access the attendance management features.
* 	Users should be able to see a list of all the classes or courses for which the user is responsible, along with their respective schedules.
* 	For each scheduled class, the user should have the option to mark the attendance by clicking on the "Mark Attendance" button.
* 	Once the user clicks the button, a user-friendly interface should appear displaying the list of enrolled students for that class.
* 	Users should be able to easily mark students as "Present" or "Absent" by clicking on their names or using a bulk selection option.
* 	The system should automatically save the attendance changes and update the records
* 	It should provide a visual representation of attendance statistics over time
* 	If a user accidentally marks a student's attendance incorrectly, the user can edit or modify it.
* 	The system should generate automated alerts to parents/guardians if a student is consistently absent or tardy.

**2.        As a teacher,** 

I want to efficiently manage my students' grades using the school administration website.

**Confirmation:**

* 	When a user logs in to the school management system website as a teacher, the user should be directed to the personalized dashboard.
* 	The system presents the user with a user-friendly interface where the user can view a list of all the classes the user teaches.
* 	Users can select a specific class to access the class roster, including the names of students enrolled.
* 	Users have the ability to input and update grades for homework, assignment, tests, etc. for each student in the class.
* 	The system automatically calculates and displays overall class averages and individual student averages for quick assessment.
* 	Users can easily provide feedback to students on their assignments, along with any additional comments.
* 	There is an option to generate and export grade reports for each student, which can be shared with parents or school administrators.
* 	The website is optimized for efficiency, allowing users to quickly navigate between classes, assignments, and student records.
* 	The security of student information and grades is maintained, ensuring that only authorized personnel can access and modify the data.

**3.            Management and Fee Payment**

My aim as a parent is to use the school management system to pay for my children's tuition and obtain receipts.

**Confirmation:**

* 	Make sure the system offers a way for parents to pay for their children's school.
* 	Make sure the payment procedure is simple to use and that it accepts a variety of payment methods.
* 	To ensure that parents receive correct and timely payment confirmations, test the receipt creation process.

**4.               System Updating and Maintenance**
As a system administrator, my goal is to ensure that the School Management System has a procedure for upgrades and maintenance that causes the fewest possible user interruptions.

**Confirmation:**

* 	Check if there is a scheduled maintenance plan communicated in advance to users.
* 	Confirm that updates are thoroughly tested in an environment before being implemented in the system.
* 	Perform tests, on the update process to ensure that the system remains functional after updates are applied.

**5.	As an admin,**

I want to be able to assign a teacher to a specific section So that, the students in that section have the appropriate teacher for their classes.

**Confirmation:**

* 	I should be able to select a section from the list of available sections.
* 	I should be able to select a teacher from the list of available teachers.
* 	If the section already has a teacher assigned, the system should prompt me for confirmation before reassigning a new teacher.


**6.	As an admin,**

I want to remove a student from a section So that, the student can be assigned to a different section or dropped from the course.

Confirmation:

* 	The admin must be able to select a student from a list of enrolled students.
* 	The admin must be able to select a section from a list of sections that the student is enrolled in.
* 	The admin must be able to confirm the removal.

**7.	Advising course,**

**As a student,** 

I want to be able to access and use the online course advising feature on the university’s website, so that I can efficiently plan my academic journey and select the appropriate courses for upcoming semesters.

**Confirmation:**

* 	I can log in to the university website using my student credentials to access the course advising feature.
* 	Once logged in, I can navigate to the "Course Advising" or "Course Selection" section of the website.
* 	The course advising section provides a clear overview of the courses offered in the upcoming semester, including course names, course codes, and brief descriptions.
* 	I can view important information about each course, such as the instructor's name, class schedule, prerequisites, and available seats.
* 	The website displays any pre-assigned courses or mandatory courses I need to take based on my academic program or major.
* 	I can search for courses using filters such as department, course type, or time slot, making it easier to find courses that fit my preferences and schedule.
* 	When I click on a specific course, I can see more detailed information, including the syllabus, textbook requirements, and any additional fees associated with the course.
*  	The website shows the current enrollment status of each course, indicating the number of available seats and the number of students already enrolled.
* 	I can add courses to a temporary "course cart" or a list of preferred courses as I review my options.
* 	The website provides a function to check for any scheduling conflicts between the courses I've selected, ensuring that I can create a feasible class schedule.
* 	Once I've finalized my course selections, I can confirm and submit my choices through the website.
* 	In case a course is already full, the website provides alternatives or a waitlist option for that course.
* 	The website may display relevant warnings or notifications if I'm trying to take a course without meeting the prerequisites.
* 	After submitting my course selections, I receive a confirmation message indicating that my choices have been recorded.
* 	The website may provide additional resources or guides on how to plan my courses for future semesters, track degree progress, and make adjustments to my academic plan.
* 	The user interface is intuitive and easy to navigate, guiding me through the course advising process without confusion.
* 	The website ensures that my course selection process is secure and that my personal information remains confidential.


**8.	Drop a course**

**As a student,**

I want to be able to easily drop a course through the university's website, ensuring a straightforward and efficient process for making adjustments to my academic schedule.

**Confirmation:**
* 	I can log in to the university website using my student credentials to access the course management features.
*	Once logged in, I can navigate to the "Course Management" or "My Courses" section of the website.
*	The course management section displays a list of the courses I am currently enrolled in for the current semester.
* 	Next to each course on the list, there is a "Drop" or "Withdraw" option that I can click on to initiate the dropping process.
* 	Upon clicking the "Drop" button for a specific course, a confirmation prompt appears, asking me to confirm my decision.
* 	The confirmation prompt includes information about the potential consequences of dropping the course, such as refund policies, the impact on my academic progress, and any deadlines.
* 	If I confirm my decision to drop the course, the website processes the request and removes the course from my schedule.
* 	The website may prompt me to provide a reason for dropping the course, which could be used for feedback and improvement purposes.
* 	After successfully dropping the course, the website provides a confirmation message indicating that the course has been dropped, and any associated fees or changes to my academic record are noted.
* 	If dropping the course has any potential impact on my progress toward fulfilling degree requirements, the website may display a reminder or notification about this.
* 	The user interface is designed to be user-friendly, making it easy for me to locate and use the "Drop" button for the desired course.
* 	In case I change my mind or drop a course accidentally, the website may provide information on any applicable add/drop deadlines or processes for re-enrolling in the course.
* 	The website ensures the security of my personal and academic information throughout the dropping process.


**9.	Faculty Evaluation**

**As a student,**

I want to be able to provide feedback and evaluate my faculty members through the university's website, so that I can contribute to improving the teaching quality and provide valuable insights for future students.

**Confirmation:**
* 	I can log in to the university website using my student credentials to access the faculty evaluation feature.
* 	Once logged in, I can navigate to the "Faculty Evaluation" or "Course Feedback" section of the website.
* 	The faculty evaluation section displays a list of the courses I am currently enrolled in or have recently completed.
* 	Next to each course on the list, there is an option to "Evaluate Faculty" or "Provide Feedback."
* 	When I choose to evaluate a faculty member, I am presented with a form that allows me to rate and provide comments on various aspects of their teaching.
* 	The evaluation form typically includes categories such as teaching effectiveness, communication, responsiveness, organization, and course content.
* 	I can rate each category on a numerical scale or select from predefined options (e.g., Excellent, Good, Fair, Poor) that reflect my experience.
* 	There is an additional section where I can provide open-ended comments to elaborate on my ratings, share specific experiences, and suggest areas for improvement.
* 	The website ensures that my feedback remains anonymous, protecting my identity and encouraging honest and constructive input.
* 	After submitting the evaluation form, the website displays a confirmation message indicating that my feedback has been recorded.
* 	If I have multiple courses with different faculty members, I can evaluate each faculty member individually for their respective courses.
* 	The user interface is designed to be intuitive, making it easy for me to locate the evaluation forms and complete them for the faculty members I want to evaluate.
* 	The website may include a reminder or notification system to encourage students to provide feedback before the evaluation period ends.
* 	The collected feedback is used to improve teaching quality, enhance the learning experience, and recognize faculty members' strengths.
* 	The website ensures the security and privacy of my feedback, preventing unauthorized access to or misuse of the information.



**10.	To get a degree in that, I can see my complete courses and the guideline.**

**As a student,**

I want to access a full overview of the courses I have completed and the degree requirements through the university’s website, allowing me to track my progress toward my degree and ensure that I meet all the necessary guidelines.

**Confirmation:**
* 	I can log in to the school website using my student credentials to access the degree tracking and requirements feature.
* 	Once logged in, I can navigate to the "Degree Progress" or "My Degree" section of the website.
* 	The degree progress section provides an organized list of the courses I have successfully completed and those that are still pending.
* 	Each completed course is displayed with its course code, title, credit hours, and the semester it was taken.
* 	Courses that fulfill specific degree requirements, such as core courses, electives, and major-related courses, are clearly labeled.
* 	The website displays a summary of the degree requirements, broken down by categories such as general education, major requirements, and electives.
* 	For each requirement category, I can view a list of courses that fulfill those requirements, along with any specific guidelines or criteria.
* 	I can track my progress toward completing each requirement category by seeing how many courses I've completed and how many are left to fulfill.
* 	The website offers a visual progress bar or a percentage indicator that gives an overview of how close I am to fulfilling all degree requirements.
* 	I can access detailed guidelines for each requirement category, including explanations of the requirements, potential variations, and any restrictions.
* 	In case I have questions or need clarification about a specific requirement, the website provides contact information for academic advisors or relevant departments.
* 	The user interface is designed to be user-friendly, allowing me to easily access my degree progress, requirements, and guidelines.
* 	If I have transferred credits or taken courses at other institutions, there is a provision to enter this information to ensure accurate tracking of my progress.
* 	The website ensures the security of my academic records and personal information, protecting my privacy while displaying my degree progress.


## 3.2	Non-Functional Requirements


**Performance Requirements:**

* 	**Response time:** The site should load within 3 seconds for at least 90% of users, regardless of location.
* 	**The ability of extension:** The site must be able to handle a simultaneous load of 1,000 users during peak hours without significant performance loss.
* 	**Speed:** The site must support a minimum of 500 requests per second. 
* 	**Operating time:** The site must have at least 99.9% uptime in any given month, excluding scheduled maintenance.
* 	**Fault tolerance:** Websites must be designed to handle server failures or other technical problems without disrupting the user experience.

**Safety Requirements:** 

* 	**Safe storage:** Store user data securely, using encryption and hashing techniques to protect against unauthorized access.
* 	**Data saving:** Set clear data retention policies and automatically delete or anonymize user data when it is no longer needed. 
* 	**Accessibility:** Make sure the site meets accessibility standards to accommodate users with disabilities.
* 	**User Interface (UI):** An intuitive and user-friendly interface design allows for easy navigation and quick access to important information.

**Security Requirements:** 

* 	**Data protection:** Ensure sensitive data, such as student records and financial information, is securely stored and transmitted using encryption and security best practices.
* 	**User authentication:** Implement secure user authentication mechanisms to prevent unauthorized access to personal information.
* 	**Regular security checks:** Perform regular security audits and vulnerability assessments to identify and address potential security threats.  

**Quality Requirements:**

* **Regular backups:** Implement regular automated website and database backups to ensure data recovery in the event of data loss or system failure.

* **Disaster recovery plan:** Have a disaster recovery plan document that outlines the actions to be taken in the event of a disaster.

* **Load balancing:** Implement load balancing to evenly distribute web traffic across multiple servers, improving site performance and reliability.

* **Storage mechanism:** Use caching for frequently accessed content to reduce server load and improve response times.  



# PDF File:

[CSE327_SRS_Group 1.pdf](https://github.com/zihan07/Infinity_Lock/files/12709581/CSE327_SRS_Group.1.pdf)
