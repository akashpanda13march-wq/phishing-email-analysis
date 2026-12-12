{\rtf1\ansi\ansicpg1252\cocoartf2908
\cocoatextscaling0\cocoaplatform0{\fonttbl\f0\froman\fcharset0 Times-Bold;\f1\froman\fcharset0 Times-Roman;\f2\fmodern\fcharset0 Courier;
}
{\colortbl;\red255\green255\blue255;\red0\green0\blue0;\red0\green0\blue233;}
{\*\expandedcolortbl;;\cssrgb\c0\c0\c0;\cssrgb\c0\c0\c93333;}
{\*\listtable{\list\listtemplateid1\listhybrid{\listlevel\levelnfc23\levelnfcn23\leveljc0\leveljcn0\levelfollow0\levelstartat0\levelspace360\levelindent0{\*\levelmarker \{disc\}}{\leveltext\leveltemplateid1\'01\uc0\u8226 ;}{\levelnumbers;}\fi-360\li720\lin720 }{\listname ;}\listid1}
{\list\listtemplateid2\listhybrid{\listlevel\levelnfc23\levelnfcn23\leveljc0\leveljcn0\levelfollow0\levelstartat0\levelspace360\levelindent0{\*\levelmarker \{disc\}}{\leveltext\leveltemplateid101\'01\uc0\u8226 ;}{\levelnumbers;}\fi-360\li720\lin720 }{\listname ;}\listid2}}
{\*\listoverridetable{\listoverride\listid1\listoverridecount0\ls1}{\listoverride\listid2\listoverridecount0\ls2}}
\paperw11900\paperh16840\margl1440\margr1440\vieww28600\viewh14880\viewkind0
\deftab720
\pard\pardeftab720\sa321\partightenfactor0

\f0\b\fs48 \cf0 \expnd0\expndtw0\kerning0
\outl0\strokewidth0 \strokec2 Phishing Email Analysis\
\pard\pardeftab720\sa298\partightenfactor0

\fs36 \cf0 Objective\
\pard\pardeftab720\sa240\partightenfactor0

\f1\b0\fs24 \cf0 Analyze a public phishing email training sample and identify suspicious indicators.\
\pard\pardeftab720\sa298\partightenfactor0

\f0\b\fs36 \cf0 Method\
\pard\pardeftab720\sa240\partightenfactor0

\f1\b0\fs24 \cf0 Reviewed the sender, email headers, message content, and link. Used Google Admin Toolbox Messageheader to inspect the header information. Did not open or visit the embedded link.\
\pard\pardeftab720\sa298\partightenfactor0

\f0\b\fs36 \cf0 Findings\
\pard\tx220\tx720\pardeftab720\li720\fi-720\sa240\partightenfactor0
\ls1\ilvl0
\f1\b0\fs24 \cf0 \kerning1\expnd0\expndtw0 \outl0\strokewidth0 {\listtext	\uc0\u8226 	}\expnd0\expndtw0\kerning0
\outl0\strokewidth0 \strokec2 The display name claims to be PayPal Security, but the sender domain is 
\f2\fs26 paypa1-security.com
\f1\fs24  (the number 
\f2\fs26 1
\f1\fs24  is used in place of the letter 
\f2\fs26 l
\f1\fs24 ).\
\ls1\ilvl0\kerning1\expnd0\expndtw0 \outl0\strokewidth0 {\listtext	\uc0\u8226 	}\expnd0\expndtw0\kerning0
\outl0\strokewidth0 \strokec2 The analyzer reported SPF and DMARC failures. It showed the sending IP as unknown.\
\ls1\ilvl0\kerning1\expnd0\expndtw0 \outl0\strokewidth0 {\listtext	\uc0\u8226 	}\expnd0\expndtw0\kerning0
\outl0\strokewidth0 \strokec2 The subject and message pressure the recipient to verify an account quickly.\
\ls1\ilvl0\kerning1\expnd0\expndtw0 \outl0\strokewidth0 {\listtext	\uc0\u8226 	}\expnd0\expndtw0\kerning0
\outl0\strokewidth0 \strokec2 The verification link uses a separate lookalike domain: 
\f2\fs26 hxxp://paypa1-verify-security[.]com/login.html
\f1\fs24 . It was not opened.\
\ls1\ilvl0\kerning1\expnd0\expndtw0 \outl0\strokewidth0 {\listtext	\uc0\u8226 	}\expnd0\expndtw0\kerning0
\outl0\strokewidth0 \strokec2 The message uses a generic greeting. No attachment or obvious spelling errors were observed.\
\pard\pardeftab720\sa298\partightenfactor0

\f0\b\fs36 \cf0 Assessment\
\pard\pardeftab720\sa240\partightenfactor0

\f1\b0\fs24 \cf0 The sample is highly suspicious and likely intended to impersonate PayPal and prompt account verification.\
\pard\pardeftab720\sa298\partightenfactor0

\f0\b\fs36 \cf0 Limitations\
\pard\pardeftab720\sa240\partightenfactor0

\f1\b0\fs24 \cf0 This is a public training sample, not an email received in my own inbox. The analyzer output does not independently confirm the sample\'92s real-world delivery or sender.\
\pard\pardeftab720\sa298\partightenfactor0

\f0\b\fs36 \cf0 Sources\
\pard\tx220\tx720\pardeftab720\li720\fi-720\sa240\partightenfactor0
\ls2\ilvl0
\f1\b0\fs24 \cf3 \kerning1\expnd0\expndtw0 \outl0\strokewidth0 {\listtext	\uc0\u8226 	}{\field{\*\fldinst{HYPERLINK "https://github.com/SilentVeil/phishing-email-analysis-lab/blob/main/samples/phishing-sample.eml"}}{\fldrslt \expnd0\expndtw0\kerning0
\ul \outl0\strokewidth0 \strokec3 Training email sample}}\cf0 \expnd0\expndtw0\kerning0
\outl0\strokewidth0 \strokec2 \
\ls2\ilvl0\cf3 \kerning1\expnd0\expndtw0 \outl0\strokewidth0 {\listtext	\uc0\u8226 	}{\field{\*\fldinst{HYPERLINK "https://toolbox.googleapps.com/apps/messageheader/"}}{\fldrslt \expnd0\expndtw0\kerning0
\ul \outl0\strokewidth0 \strokec3 Google Admin Toolbox Messageheader}}\cf0 \expnd0\expndtw0\kerning0
\outl0\strokewidth0 \strokec2 \
}