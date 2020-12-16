# Coding standard of “Superman”
# Coding Standards and Guidelines
Different modules specified in the design document are coded in the Coding phase according to the module specification. The main goal of the coding phase is to code from the design document prepared after the design phase through a high-level language and then to unit test this code. we want their programmers to maintain to some well-defined and standard style of coding called coding standards. we usually make their own coding standards and guidelines depending on what suits their organization best and based on the types of software they develop. It is very important for the programmers to maintain the coding standards otherwise the code will be rejected during code review.

#Purpose of Having Coding Standards:

•	A coding standard gives a uniform appearance to the codes written by different engineers.
•	It improves readability, and maintainability of the code and it reduces complexity also.
•	It helps in code reuse and helps to detect error easily.
•	It promotes sound programming practices and increases efficiency of the programmers.

#Advantages of Coding Guidelines:

•	Coding guidelines increase the efficiency of the software and reduces the development time.
•	Coding guidelines help in detecting errors in the early phases, so it helps to reduce the extra cost incurred by the software project.
•	If coding guidelines are maintained properly, then the software code increases readability and understand ability thus it reduces the complexity of the code.
•	It reduces the hidden cost for developing the software.

#Coding Standard  :

#Use Well-formed HTML :

Although Web browsers are generally forgiving and can ignore many mistakes, rendering most HTML as the document author intended, it is still a good idea to use well-formed HTML code, for a number of reasons. We will try to use Well-formed markup code that can be a concept that has gained importance with increased implementation of XML. While browsers did not, in general, enforce HTML language rules very closely, XML parsers do. Code is considered well formed when it is structured according to the rules for XML 1.0. These rules relate to character case, tags, nesting, and attribute values. In general, when most browsers encounter an unrecognized or extraneous tag, they ignore them. However, different browsers might deliver results in different—and unpredictable—ways. In addition, future versions of browsers might adhere to standards more closely than do current versions. Finally, code that includes such elements can be harder to read and understand, making maintenance more difficult.

#Use Well-formed CSS : 

Like any coding standard, the purpose of CSS Coding Standards is to create a baseline for collaboration and review within various aspects of the open source project and community, from core code to themes to plugins. Files within a project should appear as though created by a single entity. Above all else, create code that is readable, meaningful, consistent, and beautiful.
Structure: There are plenty of different methods for structuring a stylesheet. With the CSS in core, it is important to retain a high degree of legibility. This enables subsequent contributors to have a clear understanding of the flow of the document.
1.Use tabs, not spaces, to indent each property.
2.Add two blank lines between sections and one blank line between blocks in a section.
3.Each selector should be on its own line, ending in either a comma or an opening curly brace. Property-value pairs should be on their own line, with one tab of indentation and an ending semicolon. The closing brace should be flush left, using the same level of indentation as the opening selector. Like:

.Backgraound-image{

background-image: url('logo.jpg');

background-size: cover;

background-position: center center;

background-repeat: no-repeat;

with: 100%

height: 768px;

}
 
#Properties: 

Similar to selectors, properties that are too specific will hinder the flexibility of the design. Less is more. Make sure you are not repeating styling or introducing fixed dimensions .
Properties should be followed by a colon and a space.
All properties and values should be lowercase, except for font names and vendor-specific properties.
Use hex code for colors, or rgba() if opacity is needed. Avoid RGB format and uppercase, and shorten values when possible: #fff instead of #FFFFFF.
Use shorthand (except when overriding styles) for background, border, font, list-style, margin, and padding values as much as possible . like :

 			input {
	background: linear-gradient(#67ae55, #578842);
	box-shadow: inset 0 1px 1px #a4e388;
	border-color: #3b6e22 #3b6e22 #2c5115;
	border-width: 5px;
	border-style: solid;
	padding: 7px 24px;
	min-width: 194px;
	text-align: center;
	color: #fff;
	border-radius: 10px;
	font-weight: 600;
	font-size: 16px;
	transition: 0.5s;        }

#Values:  

There are numerous ways to input values for properties. Follow the guidelines below to help us retain a high degree of consistency.

•	Space before the value, after the colon.
•	Do not pad parentheses with spaces.
•	Always end in a semicolon.
•	Use double quotes rather than single quotes, and only when needed, such as when a font name has a space or for the values of the content property.
•	Font weights should be defined using numeric values (e.g. 400 instead of normal, 700 rather than bold).
•	0 values should not have units unless necessary, such as with transition-duration.
•	Line height should also be unit-less, unless necessary to be defined as a specific pixel value. This is more than just a style convention, but is worth mentioning here. 
•	Use a leading zero for decimal values, including in rgba().
•	Multiple comma-separated values for one property should be separated by either a space or a newline. For better readability newlines should be used for lengthier multi-part values such as those for shorthand properties like box-shadow and text-shadow, including before the first value. Values should then be indented one level in from the property.
•	Lists of values within a value, like within rgba(), should be separated by a space. Like :

.class {/*Correct usage of quotes */

background-image: url (image/bg.png);

font-family: "Helvetica Neue", sans-serif;

font-weight:700;

}

.class {/*Correct usage of zero values */

font-family: Georgia, serif;

line-height: 1.4;

text-shadow:

0-1px 0 rgba(0,0,0,0.5),

0 1px 0 #fff;

}

class { /* Correct usage of short and lengthier ulti- part values */

font-family: Consolas, Monaco, monospace;

transition-property: opacity, background, color;

box-shadow:

0 0 0 1px #5b9dd9,

0 0 2px 1px rgba(30,140, 190, 0.8);

}

 
So , this are possible coding standard and guideline for our superman . Hopefully , we will implement few more features when we will make it as a full webpage . 
