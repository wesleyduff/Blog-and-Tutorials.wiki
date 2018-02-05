# Cryptography
Encrypting sensitive data in your database.

**What is covered**
- UTF-8 
- Base64
- OpenSSL Cipher (TripleDes)

## What is a Byte?
> The byte (/baɪt/) is a unit of digital information that most commonly consists of eight bits. Historically, the byte was the number of bits used to encode a single character of text in a computer[1][2] and for this reason it is the smallest addressable unit of memory in many computer architectures. - -https://en.wikipedia.org/wiki/Byte

## What is UTF-8
Before we can define UTF-8, we need to look to the past. The computer was first invented in America. So you can guess that all character encodings for displaying English to the screen would be in the unaccented English alphabet. Each character had a code. These codes ranged from 32 - 127. These codes were called ASCII. Space was 32, the letter “A” was 65, etc. These characters could be stored in 7 bits. During the beginning most computers in those days were using 8 bit bytes. So, a whole byte was left over. Developers notices this and this is where the world started to put their special characters or even their whole alphabet. You can guess that codes 128 and up could be anything from Icelandic to Russian's special characters and/or alphabets. Not all countries could use this to contain the needed characters for their nationality. This is where Unicode came into the picture. But wait, what about codes 1-32. These were called "un-printable" characters. They were used for control characters, like 7 which made your computer beep and 12 which caused the current page of paper to go flying out of the printer and a new one to be fed in.

This leads us to *Unicode*. Unicode was a brave effort to create a single character set that included every reasonable writing system on the planet and some make-believe ones like Klingon, too.
Each character can be set with a magic number with a preceding *U+*. The U+ means “Unicode” and the numbers are hexadecimal, which are the magic numbers called *code points*. There is no real limit on the number of letters that Unicode can define and in fact they have gone beyond 65,536 characters.

Encoding Unicode was a struggle at first till *UTF-8* was invented. *UTF-8* was another system for storing your string of Unicode code points, those magic U+ numbers, in memory using 8 bit bytes. In UTF-8, every code point from 0-127 is stored in a single byte. Only code points 128 and above are stored using 2, 3, in fact, up to 6 bytes. 

Long story short UTF-8 means, now we have an encoding to use where we can transfer strings across the internet in pretty much any language.

## What is Base64
> Base64 is a group of similar binary-to-text encoding schemes that represent binary data in an ASCII string format by translating it into a radix-64 representation. The term Base64 originates from a specific MIME content transfer encoding.
Each base64 digit represents exactly 6 bits of data. Three 8-bit bytes (i.e., a total of 24 bits) can therefore be represented by four 6-bit base64 encodings. https://en.wikipedia.org/wiki/Base64

Base64 was used on early dialup systems to be guaranteed the characters were the characters that were expected, mostly just ASCII characters. This was before the Unicode system was put in place. 

You can see the 0-63 character mapping table on https://en.wikipedia.org/wiki/Base64 and view the Base64 Table. 

Base64 does not mean your content is secure! Keep that in mind. In order to keep your content secure, you must encrypt your content with a cipher.

## What is OpenSSL Ciphers

### How to use the OpenSSL Cipher TripleDes
