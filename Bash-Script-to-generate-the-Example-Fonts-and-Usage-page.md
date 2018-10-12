# Bash Script to generate the Example Fonts and Usage page

The following Bash script, created by [Justin Hartman][author] was used to 
create the [[FIGlet Example Fonts and Usage|FIGlet-Example-Fonts-and-Usage]] 
page. 

This script is being published here and is licensed under the 
[AGPL-3.0][license] license for anyone to use.

```bash
#!/bin/bash
#
# A script that generates and outputs each font in the FIGlet library.
#
# Copyright: Copyright (C) 2018 Justin Hartman (https://justinhartman.blog)
# Author   : Justin Hartman <justin@hartman.me> (https://justinhartman.blog)
# License  : https://opensource.org/licenses/AGPL-3.0 AGPL-3.0
#
# This program is free software: you can redistribute it and/or modify
# it under the terms of the GNU Affero General Public License as
# published by the Free Software Foundation, either version 3 of the
# License, or (at your option) any later version.
#
# This program is distributed in the hope that it will be useful,
# but WITHOUT ANY WARRANTY; without even the implied warranty of
# MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the
# GNU Affero General Public License for more details.
#
# You should have received a copy of the GNU Affero General Public License
# along with this program. If not, see <https://www.gnu.org/licenses/>.

# Setup some variables.
TEXT="Hello, world!"
PATH="${PWD}/figlet.md"
FIGLET="/usr/local/bin/figlet"
export TEXT PATH FIGLET

# Generates the Table of Contents.
table_of_contents()
{
    echo -e "The following list is an example of the output of all the fonts available" > "${PATH}"
    echo -e "in FIGlet.\n" >> "${PATH}"
    echo -e "- [Font Usage](#font-usage)" >> "${PATH}"
    echo -e "- [Font Examples](#font-examples)" >> "${PATH}"
    echo -e "  - [Standard Fonts](#standard-fonts)" >> "${PATH}"
    echo -e "    - [banner](#banner)" >> "${PATH}"
    echo -e "    - [big](#big)" >> "${PATH}"
    echo -e "    - [block](#block)" >> "${PATH}"
    echo -e "    - [bubble](#bubble)" >> "${PATH}"
    echo -e "    - [digital](#digital)" >> "${PATH}"
    echo -e "    - [ivrit](#ivrit)" >> "${PATH}"
    echo -e "    - [lean](#lean)" >> "${PATH}"
    echo -e "    - [mini](#mini)" >> "${PATH}"
    echo -e "    - [script](#script)" >> "${PATH}"
    echo -e "    - [shadow](#shadow)" >> "${PATH}"
    echo -e "    - [slant](#slant)" >> "${PATH}"
    echo -e "    - [small](#small)" >> "${PATH}"
    echo -e "    - [smscript](#smscript)" >> "${PATH}"
    echo -e "    - [smshadow](#smshadow)" >> "${PATH}"
    echo -e "    - [smslant](#smslant)" >> "${PATH}"
    echo -e "    - [standard](#standard)" >> "${PATH}"
    echo -e "    - [term](#term)" >> "${PATH}"
    echo -e "  - [International Fonts](#international-fonts)" >> "${PATH}"
    echo -e "    - [jerusalem](#jerusalem)" >> "${PATH}"
    echo -e "    - [katakana](#katakana)" >> "${PATH}"
    echo -e "    - [morse](#morse)" >> "${PATH}"
    echo -e "    - [moscow](#moscow)" >> "${PATH}"
    echo -e "    - [mshebrew210](#mshebrew210)" >> "${PATH}"
    echo -e "    - [ntgreek](#ntgreek)" >> "${PATH}"
    echo -e "    - [runic](#runic)" >> "${PATH}"
    echo -e "    - [runyc](#runyc)" >> "${PATH}"
    echo -e "    - [smtengwar](#smtengwar)" >> "${PATH}"
    echo -e "    - [tengwar](#tengwar)" >> "${PATH}"
    echo -e "  - [Contributed Fonts](#contributed-fonts)" >> "${PATH}"
    echo -e "    - [3-d](#3-d)" >> "${PATH}"
    echo -e "    - [3x5](#3x5)" >> "${PATH}"
    echo -e "    - [5lineoblique](#5lineoblique)" >> "${PATH}"
    echo -e "    - [acrobatic](#acrobatic)" >> "${PATH}"
    echo -e "    - [alligator2](#alligator2)" >> "${PATH}"
    echo -e "    - [alligator](#alligator)" >> "${PATH}"
    echo -e "    - [alphabet](#alphabet)" >> "${PATH}"
    echo -e "    - [avatar](#avatar)" >> "${PATH}"
    echo -e "    - [banner3-D](#banner3-d)" >> "${PATH}"
    echo -e "    - [banner3](#banner3)" >> "${PATH}"
    echo -e "    - [banner4](#banner4)" >> "${PATH}"
    echo -e "    - [barbwire](#barbwire)" >> "${PATH}"
    echo -e "    - [basic](#basic)" >> "${PATH}"
    echo -e "    - [bell](#bell)" >> "${PATH}"
    echo -e "    - [bigchief](#bigchief)" >> "${PATH}"
    echo -e "    - [binary](#binary)" >> "${PATH}"
    echo -e "    - [broadway](#broadway)" >> "${PATH}"
    echo -e "    - [bulbhead](#bulbhead)" >> "${PATH}"
    echo -e "    - [calgphy2](#calgphy2)" >> "${PATH}"
    echo -e "    - [caligraphy](#caligraphy)" >> "${PATH}"
    echo -e "    - [catwalk](#catwalk)" >> "${PATH}"
    echo -e "    - [chunky](#chunky)" >> "${PATH}"
    echo -e "    - [coinstak](#coinstak)" >> "${PATH}"
    echo -e "    - [colossal](#colossal)" >> "${PATH}"
    echo -e "    - [computer](#computer)" >> "${PATH}"
    echo -e "    - [contessa](#contessa)" >> "${PATH}"
    echo -e "    - [contrast](#contrast)" >> "${PATH}"
    echo -e "    - [cosmic](#cosmic)" >> "${PATH}"
    echo -e "    - [cosmike](#cosmike)" >> "${PATH}"
    echo -e "    - [crawford](#crawford)" >> "${PATH}"
    echo -e "    - [cricket](#cricket)" >> "${PATH}"
    echo -e "    - [cyberlarge](#cyberlarge)" >> "${PATH}"
    echo -e "    - [cybermedium](#cybermedium)" >> "${PATH}"
    echo -e "    - [cybersmall](#cybersmall)" >> "${PATH}"
    echo -e "    - [decimal](#decimal)" >> "${PATH}"
    echo -e "    - [diamond](#diamond)" >> "${PATH}"
    echo -e "    - [doh](#doh)" >> "${PATH}"
    echo -e "    - [doom](#doom)" >> "${PATH}"
    echo -e "    - [dotmatrix](#dotmatrix)" >> "${PATH}"
    echo -e "    - [double](#double)" >> "${PATH}"
    echo -e "    - [drpepper](#drpepper)" >> "${PATH}"
    echo -e "    - [dwhistled](#dwhistled)" >> "${PATH}"
    echo -e "    - [eftichess](#eftichess)" >> "${PATH}"
    echo -e "    - [eftifont](#eftifont)" >> "${PATH}"
    echo -e "    - [eftipiti](#eftipiti)" >> "${PATH}"
    echo -e "    - [eftirobot](#eftirobot)" >> "${PATH}"
    echo -e "    - [eftitalic](#eftitalic)" >> "${PATH}"
    echo -e "    - [eftiwall](#eftiwall)" >> "${PATH}"
    echo -e "    - [eftiwater](#eftiwater)" >> "${PATH}"
    echo -e "    - [epic](#epic)" >> "${PATH}"
    echo -e "    - [fender](#fender)" >> "${PATH}"
    echo -e "    - [fourtops](#fourtops)" >> "${PATH}"
    echo -e "    - [fraktur](#fraktur)" >> "${PATH}"
    echo -e "    - [fuzzy](#fuzzy)" >> "${PATH}"
    echo -e "    - [goofy](#goofy)" >> "${PATH}"
    echo -e "    - [gothic](#gothic)" >> "${PATH}"
    echo -e "    - [graceful](#graceful)" >> "${PATH}"
    echo -e "    - [gradient](#gradient)" >> "${PATH}"
    echo -e "    - [graffiti](#graffiti)" >> "${PATH}"
    echo -e "    - [hex](#hex)" >> "${PATH}"
    echo -e "    - [hollywood](#hollywood)" >> "${PATH}"
    echo -e "    - [invita](#invita)" >> "${PATH}"
    echo -e "    - [isometric1](#isometric1)" >> "${PATH}"
    echo -e "    - [isometric2](#isometric2)" >> "${PATH}"
    echo -e "    - [isometric3](#isometric3)" >> "${PATH}"
    echo -e "    - [isometric4](#isometric4)" >> "${PATH}"
    echo -e "    - [italic](#italic)" >> "${PATH}"
    echo -e "    - [jazmine](#jazmine)" >> "${PATH}"
    echo -e "    - [kban](#kban)" >> "${PATH}"
    echo -e "    - [l4me](#l4me)" >> "${PATH}"
    echo -e "    - [larry3d](#larry3d)" >> "${PATH}"
    echo -e "    - [lcd](#lcd)" >> "${PATH}"
    echo -e "    - [letters](#letters)" >> "${PATH}"
    echo -e "    - [linux](#linux)" >> "${PATH}"
    echo -e "    - [lockergnome](#lockergnome)" >> "${PATH}"
    echo -e "    - [madrid](#madrid)" >> "${PATH}"
    echo -e "    - [marquee](#marquee)" >> "${PATH}"
    echo -e "    - [maxfour](#maxfour)" >> "${PATH}"
    echo -e "    - [mike](#mike)" >> "${PATH}"
    echo -e "    - [mirror](#mirror)" >> "${PATH}"
    echo -e "    - [nancyj-fancy](#nancyj-fancy)" >> "${PATH}"
    echo -e "    - [nancyj](#nancyj)" >> "${PATH}"
    echo -e "    - [nancyj-underlined](#nancyj-underlined)" >> "${PATH}"
    echo -e "    - [nipples](#nipples)" >> "${PATH}"
    echo -e "    - [nvscript](#nvscript)" >> "${PATH}"
    echo -e "    - [o8](#o8)" >> "${PATH}"
    echo -e "    - [octal](#octal)" >> "${PATH}"
    echo -e "    - [ogre](#ogre)" >> "${PATH}"
    echo -e "    - [os2](#os2)" >> "${PATH}"
    echo -e "    - [pawp](#pawp)" >> "${PATH}"
    echo -e "    - [peaks](#peaks)" >> "${PATH}"
    echo -e "    - [pebbles](#pebbles)" >> "${PATH}"
    echo -e "    - [pepper](#pepper)" >> "${PATH}"
    echo -e "    - [poison](#poison)" >> "${PATH}"
    echo -e "    - [puffy](#puffy)" >> "${PATH}"
    echo -e "    - [pyramid](#pyramid)" >> "${PATH}"
    echo -e "    - [rectangles](#rectangles)" >> "${PATH}"
    echo -e "    - [relief2](#relief2)" >> "${PATH}"
    echo -e "    - [relief](#relief)" >> "${PATH}"
    echo -e "    - [rev](#rev)" >> "${PATH}"
    echo -e "    - [roman](#roman)" >> "${PATH}"
    echo -e "    - [rot13](#rot13)" >> "${PATH}"
    echo -e "    - [rounded](#rounded)" >> "${PATH}"
    echo -e "    - [rowancap](#rowancap)" >> "${PATH}"
    echo -e "    - [rozzo](#rozzo)" >> "${PATH}"
    echo -e "    - [sblood](#sblood)" >> "${PATH}"
    echo -e "    - [serifcap](#serifcap)" >> "${PATH}"
    echo -e "    - [short](#short)" >> "${PATH}"
    echo -e "    - [slide](#slide)" >> "${PATH}"
    echo -e "    - [slscript](#slscript)" >> "${PATH}"
    echo -e "    - [smisome1](#smisome1)" >> "${PATH}"
    echo -e "    - [smkeyboard](#smkeyboard)" >> "${PATH}"
    echo -e "    - [speed](#speed)" >> "${PATH}"
    echo -e "    - [stacey](#stacey)" >> "${PATH}"
    echo -e "    - [stampatello](#stampatello)" >> "${PATH}"
    echo -e "    - [starwars](#starwars)" >> "${PATH}"
    echo -e "    - [stellar](#stellar)" >> "${PATH}"
    echo -e "    - [stop](#stop)" >> "${PATH}"
    echo -e "    - [straight](#straight)" >> "${PATH}"
    echo -e "    - [tanja](#tanja)" >> "${PATH}"
    echo -e "    - [thick](#thick)" >> "${PATH}"
    echo -e "    - [thin](#thin)" >> "${PATH}"
    echo -e "    - [threepoint](#threepoint)" >> "${PATH}"
    echo -e "    - [ticks](#ticks)" >> "${PATH}"
    echo -e "    - [ticksslant](#ticksslant)" >> "${PATH}"
    echo -e "    - [tinker-toy](#tinker-toy)" >> "${PATH}"
    echo -e "    - [tombstone](#tombstone)" >> "${PATH}"
    echo -e "    - [trek](#trek)" >> "${PATH}"
    echo -e "    - [tsalagi](#tsalagi)" >> "${PATH}"
    echo -e "    - [twopoint](#twopoint)" >> "${PATH}"
    echo -e "    - [univers](#univers)" >> "${PATH}"
    echo -e "    - [usaflag](#usaflag)" >> "${PATH}"
    echo -e "    - [weird](#weird)" >> "${PATH}"
    echo -e "    - [whimsy](#whimsy)\n" >> "${PATH}"
}

# Outputs the Font Usage options for FIGlet.
font_usage()
{
    echo -e "## Font Usage\n" >> "${PATH}"
    echo -e "If you would like to use any of these fonts, simply specify the" >> "${PATH}"
    echo -e "\`-f\` flag followed by the font name from within your terminal window.\n" >> "${PATH}"
    echo -e "Here is an example output using the \`stop\` font:\n" >> "${PATH}"
    echo -e "\`\`\`console" >> "${PATH}"
    echo -e "$ figlet -f stop Hello, world!" >> "${PATH}"
    echo -e " _     _       _ _                             _     _ _" >> "${PATH}"
    echo -e "| |   | |     | | |                           | |   | | |" >> "${PATH}"
    echo -e "| |__ | | ____| | | ___      _ _ _  ___   ____| | _ | | |" >> "${PATH}"
    echo -e "|  __)| |/ _  ) | |/ _ \    | | | |/ _ \ / ___) |/ || |_|" >> "${PATH}"
    echo -e "| |   | ( (/ /| | | |_| |   | | | | |_| | |   | ( (_| |_" >> "${PATH}"
    echo -e "|_|   |_|\____)_|_|\___( )   \____|\___/|_|   |_|\____|_|" >> "${PATH}"
    echo -e "                       |/" >> "${PATH}"
    echo -e "\`\`\`\n" >> "${PATH}"
    echo -e "And another using the \`slant\` font:\n" >> "${PATH}"
    echo -e "\`\`\`console" >> "${PATH}"
    echo -e "$ figlet -f slant Hello, world!" >> "${PATH}"
    echo -e "    __  __     ____                               __    ____" >> "${PATH}"
    echo -e "   / / / /__  / / /___       _      ______  _____/ /___/ / /" >> "${PATH}"
    echo -e "  / /_/ / _ \/ / / __ \     | | /| / / __ \/ ___/ / __  / /" >> "${PATH}"
    echo -e " / __  /  __/ / / /_/ /     | |/ |/ / /_/ / /  / / /_/ /_/" >> "${PATH}"
    echo -e "/_/ /_/\___/_/_/\____( )    |__/|__/\____/_/  /_/\__,_(_)" >> "${PATH}"
    echo -e "                     |/" >> "${PATH}"
    echo -e "\`\`\`\n" >> "${PATH}"
    echo -e "## Font Examples\n" >> "${PATH}"
    echo -e "The following examples are broken down into three categories. These are" >> "${PATH}"
    echo -e "Standard, International and Contributed fonts.\n" >> "${PATH}"
}

# Generates the Standard Fonts.
standard_fonts()
{
    # Output the main heading.
    echo -e "### Standard Fonts\n" >> "${PATH}" &&

    # Output the Standard fonts.
    echo -e "#### banner \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f banner "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### big \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f big "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### block \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f block "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### bubble \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f bubble "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### digital \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f digital "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### ivrit \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f ivrit "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### lean \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f lean "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### mini \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f mini "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### script \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f script "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### shadow \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f shadow "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### slant \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f slant "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### small \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f small "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### smscript \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f smscript "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### smshadow \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f smshadow "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### smslant \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f smslant "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### standard \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f standard "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### term \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f term "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}"
}

# Generates the International Fonts.
international_fonts()
{
    # Output the main heading.
    echo -e "### International Fonts\n" >> "${PATH}" &&

    # Output the International fonts.
    # echo -e "#### cjkfonts \n\n\`\`\`text" >> "${PATH}" && \
    # "${FIGLET}" -f cjkfonts "${TEXT}" >> "${PATH}" && \
    # echo -e "\`\`\`\n" >> "${PATH}" &&

    # echo -e "#### febrew \n\n\`\`\`text" >> "${PATH}" && \
    # "${FIGLET}" -f febrew "${TEXT}" >> "${PATH}" && \
    # echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### jerusalem \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f jerusalem "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### katakana \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f katakana "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### morse \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f morse "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### moscow \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f moscow "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### mshebrew210 \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f mshebrew210 "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### ntgreek \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f ntgreek "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### runic \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f runic "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### runyc \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f runyc "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### smtengwar \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f smtengwar "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### tengwar \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f tengwar "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}"
}

# Generates the MS-Dos Fonts. This method doesn't work so it's not called later
# on in the script.
msdos_fonts()
{
    # Output the main heading.
    echo -e "### MS-Dos \n" >> "${PATH}" &&

    # Output the MS-Dos fonts.
    echo -e "#### dosrebel \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f dosrebel "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}"
}

# Generates the Contributed Fonts.
contributed_fonts()
{
    # Output the main heading.
    echo -e "### Contributed Fonts\n" >> "${PATH}" &&

    # Output the Contributed fonts.
    echo -e "#### 3-d \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f 3-d "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### 3x5 \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f 3x5 "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### 5lineoblique \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f 5lineoblique "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### acrobatic \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f acrobatic "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### alligator2 \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f alligator2 "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### alligator \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f alligator "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### alphabet \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f alphabet "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### avatar \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f avatar "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### banner3-D \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f banner3-D "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### banner3 \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f banner3 "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### banner4 \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f banner4 "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### barbwire \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f barbwire "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### basic \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f basic "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    # echo -e "#### bdff \n\n\`\`\`text" >> "${PATH}" && \
    # "${FIGLET}" -f bdff "${TEXT}" >> "${PATH}" && \
    # echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### bell \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f bell "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### bigchief \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f bigchief "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### binary \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f binary "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### broadway \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f broadway "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### bulbhead \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f bulbhead "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    # echo -e "#### C64-f \n\n\`\`\`text" >> "${PATH}" && \
    # "${FIGLET}" -f C64-f "${TEXT}" >> "${PATH}" && \
    # echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### calgphy2 \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f calgphy2 "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### caligraphy \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f caligraphy "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### catwalk \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f catwalk "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### chunky \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f chunky "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### coinstak \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f coinstak "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### colossal \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f colossal "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### computer \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f computer "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### contessa \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f contessa "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### contrast \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f contrast "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### cosmic \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f cosmic "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### cosmike \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f cosmike "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### crawford \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f crawford "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### cricket \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f cricket "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### cyberlarge \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f cyberlarge "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### cybermedium \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f cybermedium "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### cybersmall \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f cybersmall "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### decimal \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f decimal "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### diamond \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f diamond "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### doh \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f doh "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### doom \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f doom "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### dotmatrix \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f dotmatrix "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### double \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f double "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### drpepper \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f drpepper "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### dwhistled \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f dwhistled "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### eftichess \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f eftichess "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### eftifont \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f eftifont "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### eftipiti \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f eftipiti "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### eftirobot \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f eftirobot "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### eftitalic \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f eftitalic "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### eftiwall \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f eftiwall "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### eftiwater \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f eftiwater "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### epic \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f epic "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### fender \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f fender "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### fourtops \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f fourtops "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### fraktur \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f fraktur "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### fuzzy \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f fuzzy "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### goofy \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f goofy "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### gothic \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f gothic "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### graceful \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f graceful "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### gradient \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f gradient "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### graffiti \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f graffiti "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### hex \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f hex "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### hollywood \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f hollywood "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### invita \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f invita "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### isometric1 \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f isometric1 "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### isometric2 \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f isometric2 "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### isometric3 \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f isometric3 "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### isometric4 \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f isometric4 "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### italic \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f italic "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### jazmine \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f jazmine "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### kban \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f kban "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### l4me \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f l4me "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### larry3d \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f larry3d "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### lcd \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f lcd "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### letters \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f letters "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### linux \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f linux "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### lockergnome \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f lockergnome "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    # echo -e "#### lower \n\n\`\`\`text" >> "${PATH}" && \
    # "${FIGLET}" -f lower "${TEXT}" >> "${PATH}" && \
    # echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### madrid \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f madrid "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### marquee \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f marquee "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### maxfour \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f maxfour "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### mike \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f mike "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### mirror \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f mirror "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### nancyj-fancy \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f nancyj-fancy "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### nancyj \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f nancyj "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### nancyj-underlined \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f nancyj-underlined "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### nipples \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f nipples "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    # echo -e "#### null \n\n\`\`\`text" >> "${PATH}" && \
    # "${FIGLET}" -f null "${TEXT}" >> "${PATH}" && \
    # echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### nvscript \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f nvscript "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### o8 \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f o8 "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### octal \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f octal "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### ogre \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f ogre "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### os2 \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f os2 "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### pawp \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f pawp "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### peaks \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f peaks "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### pebbles \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f pebbles "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### pepper \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f pepper "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### poison \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f poison "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### puffy \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f puffy "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### pyramid \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f pyramid "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### rectangles \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f rectangles "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### relief2 \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f relief2 "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### relief \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f relief "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### rev \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f rev "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### roman \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f roman "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### rot13 \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f rot13 "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### rounded \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f rounded "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### rowancap \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f rowancap "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### rozzo \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f rozzo "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### sblood \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f sblood "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### serifcap \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f serifcap "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### short \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f short "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### slide \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f slide "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### slscript \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f slscript "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### smisome1 \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f smisome1 "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### smkeyboard \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f smkeyboard "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### speed \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f speed "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### stacey \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f stacey "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### stampatello \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f stampatello "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### starwars \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f starwars "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### stellar \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f stellar "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### stop \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f stop "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### straight \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f straight "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    # echo -e "#### swap \n\n\`\`\`text" >> "${PATH}" && \
    # "${FIGLET}" -f swap "${TEXT}" >> "${PATH}" && \
    # echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### tanja \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f tanja "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### thick \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f thick "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### thin \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f thin "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### threepoint \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f threepoint "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### ticks \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f ticks "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### ticksslant \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f ticksslant "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### tinker-toy \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f tinker-toy "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### tombstone \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f tombstone "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### trek \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f trek "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### tsalagi \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f tsalagi "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### twopoint \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f twopoint "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### univers \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f univers "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### usaflag \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f usaflag "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### weird \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f weird "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`\n" >> "${PATH}" &&

    echo -e "#### whimsy \n\n\`\`\`text" >> "${PATH}" && \
    "${FIGLET}" -f whimsy "${TEXT}" >> "${PATH}" && \
    echo -e "\`\`\`" >> "${PATH}"
}

# Run the methods.
table_of_contents
font_usage
standard_fonts
international_fonts
# msdos_fonts
contributed_fonts

# Exit gracefully.
exit 0
```

[author]: https://github.com/justinhartman
[license]: https://opensource.org/licenses/AGPL-3.0