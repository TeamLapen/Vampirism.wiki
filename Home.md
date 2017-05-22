<!-- WIKIDOC CONFIG
--filename documentation.pdf
--page-size A4
--margin-top 2cm
--margin-left 2cm
--margin-bottom 2cm
--margin-right 2cm
--footer-font-name Verdana
--footer-font-size 6
--footer-spacing 10
--footer-right [page]
WIKIDOC CONFIG -->

<!-- WIKIDOC HTMLHEAD
<html>
 <head>
  <STYLE type='text/css'>
	html { font-family: Verdana, Geneva, sans-serif; font-size: 13px; }
	.covertitle { padding-top: 40%; text-align: right; font-size: 40px; }
	.generated { font-size: 12px; }

	table { border-collapse: collapse;  margin: 1em auto 1em auto; width: 90%; border: 1px solid #ccc; }
	tr td:first-child { border-right: 1px solid #ccc; width: 2.5cm !important;  }
	table tr:first-child { background-color: #ddd; }
	table td { font-family: Verdana,Geneva,sans-serif; font-size: 8pt; vertical-align: top; padding: 5px; }

	h1 { page-break-before: always; font-size: 26.6px; }
	h2 { margin-top: 3ex; font-size: 20px; }
	h3 { margin-top: 3ex; 13.3px}

	.breakbefore { page-break-before: always; }
	.wiki_only { display: none; }
  </STYLE>
 </head>
 <body>
WIKIDOC HTMLHEAD -->

<!-- WIKIDOC HTMLFOOT
 </body>
</html>
WIKIDOC HTMLFOOT -->

<!-- the following WIKIDOC comments are optional -->

<!-- WIKIDOC COVER
<div class='covertitle'><b>Example</b> Documentation<br><span class='generated'>generated from github wiki: ###_WIKIDOC_GENDATE_###</span></div>
WIKIDOC COVER -->

<!-- WIKIDOC TOCXSL
<?xml version="1.0" encoding="UTF-8"?>
<xsl:stylesheet version="2.0"
                xmlns:xsl="http://www.w3.org/1999/XSL/Transform"
                xmlns:outline="http://wkhtmltopdf.org/outline"
                xmlns="http://www.w3.org/1999/xhtml">
  <xsl:output doctype-public="-//W3C//DTD XHTML 1.0 Strict//EN"
              doctype-system="http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd"
              indent="yes" />
  <xsl:template match="outline:outline">
    <html>
      <head>
        <title>Contents</title>
        <meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
        <style>
          h1 {
            text-align: left;
            font-size: 26.6px;
            font-family: verdana;
          }
          div {border-bottom: 1px dashed rgb(200,200,200);}
          span {float: right;}
          li {list-style: none;}
          ul {
            font-size: 13px;
            font-family: verdana;
          }
          ul ul {font-size: 85%; }
          ul {padding-left: 0em; }
          ul ul {padding-left: 1em;}
          a {text-decoration:none; color: black;}
          ul.toplevel li { margin-bottom: 1em;  }
          ul.sublevels li { margin-bottom: 0em;  }
          ul li:last-child { margin-bottom: 1em; }
        </style>
      </head>
      <body>
        <h1>Contents</h1>
        <ul class="toplevel"><xsl:apply-templates select="outline:item/outline:item"/></ul>
      </body>
    </html>
  </xsl:template>
  <xsl:template match="outline:item">
     <li>
      <xsl:if test="(@title!='') and (@title!='Contents')">
        <div>
          <a>
            <xsl:if test="@link">
              <xsl:attribute name="href"><xsl:value-of select="@link"/></xsl:attribute>
            </xsl:if>
            <xsl:if test="@backLink">
              <xsl:attribute name="name"><xsl:value-of select="@backLink"/></xsl:attribute>
            </xsl:if>
            <xsl:value-of select="@title" /> 
          </a>
          <span> <xsl:value-of select="@page" /> </span>
        </div>
      </xsl:if>
      <ul class="sublevels">
        <xsl:comment>added to prevent self-closing tags in QtXmlPatterns</xsl:comment>
        <xsl:apply-templates select="outline:item"/>
      </ul>
    </li>
  </xsl:template>
</xsl:stylesheet>
WIKIDOC TOCXSL -->

<!-- end of wikidoc config section -->

<!-- WIKIDOC PDFONLY
<h1>###_WIKIDOC_TITLE_###</h1>
WIKIDOC PDFONLY -->

# Vampirism Wiki
***
Welcome to the Vampirism wiki! This is a work in progress, so feel free to contact us about anything that seems inaccurate or incomplete.

## What is the Vampirism mod?
***
This mod allows you to become a vampire in Minecraft.  
See the Minecraft forum for more complete description: [Here](http://www.minecraftforum.net/forums/mapping-and-modding/minecraft-mods/wip-mods/2364443-vampirism-become-a-vampire)    

<img src="https://picload.org/image/rgrlicod/2016-04-09_23.17.35.png" width="1000">


## Minecraft 1.9
The version for Minecraft 1.9 is under active development and currently in an alpha state.  
It is not recommend to use this in a "productive" world, unless you reeaaly want to, since there will be some bugs, missing things or else. But any help testing it is appreciated.  
There currently is no in-game guide book and this wiki is not complete so it is recommend to install a mod like [Just Enough Items](http://minecraft.curseforge.com/projects/just-enough-items-jei?gameCategorySlug=mc-mods&projectID=238222) to be able to see the recipes. 
Please make sure to always use a more or less up-to-date version of Forge 1.9, since there is no recommend version of it yet.  
Also please report any issues you face on the Minecraft Forum Thread  

### Links
##### [Getting Started](https://github.com/TeamLapen/Vampirism/wiki/Getting-Started)

##### [Configuration](https://github.com/TeamLapen/Vampirism/wiki/Configuration)

##### [Troubleshooting](https://github.com/TeamLapen/Vampirism/wiki/Troubleshooting)

##### [Biteable Creatures](https://github.com/TeamLapen/Vampirism/wiki/Biteable-Creatures)

##### [Download](http://minecraft.curseforge.com/projects/vampirism-become-a-vampire/files?filter-game-version=1738749986%3A552&filter-status=1)   

##### [Commands and Cheats](https://github.com/TeamLapen/Vampirism/wiki/Commands-and-Cheats)


## Minecraft 1.7.10
The version for Minecraft 1.7.10 won't be actively developed, but bug-fixes or support will be provided.
#### Links

##### [Getting Started](https://github.com/TeamLapen/Vampirism/wiki/[1.7.10]-Getting-Started)

##### [Configuration](https://github.com/TeamLapen/Vampirism/wiki/[1.7.10]-Configuration)

##### [Troubleshooting](https://github.com/TeamLapen/Vampirism/wiki/[1.7.10]-Troubleshooting)

##### [Biteable Creatures](https://github.com/TeamLapen/Vampirism/wiki/[1.7.10]-Biteable-Creatures)

##### [Download](http://minecraft.curseforge.com/mc-mods/233029-vampirism-become-a-vampire)

##### [Guide Book](https://github.com/TeamLapen/Vampirism/wiki/[1.7.10]-Guide-Book)

##### [Commands and Cheats](https://github.com/TeamLapen/Vampirism/wiki/[1.7.10]-Commands-and-Cheats)

## How you can help
If you want to help there are a few things you can do:
* Give feedback. We love to here your suggestions and your feedback. Just post them in the Forum Thread  
* Translate. You can translate Vampirism [here](https://crowdin.com/project/vampirism)
* Create convertible textures. Take a look [here](https://github.com/TeamLapen/Vampirism/wiki/Biteable-Creatures#adding-a-new-convertible-creature)
* Help coding. If you have some experience with Minecraft modding and want to help, contact maxanier.

### Created by maxanier, Mistadon and wildbill22