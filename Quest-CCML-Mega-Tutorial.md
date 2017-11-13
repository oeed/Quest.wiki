This is going to be another fairly large tutorial. If you haven’t already seen it, you should checkout Quest. Simply put, it’s an HTML(ish) web browser which functions as close to a standard web browser as I could realistically make it in ComputerCraft given the screen space, storage space, character size and HTTP limitations that exist. You can use things like PHP, Node.JS, or even ASP if you’re strange enough. You can also make plain old static web pages, which is where we will start.  

Even if you’ve made tons of HTML pages before, there are a number of notable differences. However, I’ve tried to make everything as close as possible to HTML, you’d be rather surprised how much is identical. In fact, if you haven’t used HTML before I’d recommend learning the basics somewhere else first, I’m going to be fairly specific about the differences rather than teaching from scratch.  

# Creating Your First Page  
The first and most important difference when creating a page is the doctype. In most cases you’ve probably haven’t really touched the page doctype. When creating a CCML page (the special for of HTML for Quest) you must set the page doctype. If you don’t the page simply won’t load, it’ll just give an error. This is to prevent normal web pages loading and screwing up/crashing the browser.  

In terms of storing/hosting this page, you have a few options. The first and probably best way at this stage is to just create a file called index.ccml on your computer and edit that. You could also use Quest Host or host it on your own server, but it’s quicker an easier to just store it on the computer.  

So, here’s a basic page template, it doesn't have much at this stage, but it will help you get started.  
`<!DOCTYPE ccml>`    
`<html>`    
`<head>`    
`<title>Welcome to your website!</title>`    
`</head>`    
`<body>`    
`<br>`    
`<h>Welcome to your website!</h>`    
`<br>`    
`<p width="46" align="center">`    
`Paragraph text.`    
`</p>`    
`</body>`    
`</html>`    

You’ll notice that the heading isn't called h1, h2, etc. Due to the fact that you cannot have multiple font sizes in ComputerCraft there isn't really a need for multiple heading sizes. By default headings are full width and centred.  

You’ll notice that there isn't any CSS. I feel like it’s over complex for what needs to be displayed, so at this stage everything is done using attributes. The next section explains them in greater depth.  

# Using Element Attributes  
As mentioned in the previous section, how elements look is determined by element attributes, not CSS. Most elements within the body take the following attributes:  
Note: color can also be used instead of colour, you don’t need to use the British spelling.  

colour (text colour)  
bgcolour (background colour)  
height  
width  

You can use the colour attributes like this:  
`<p bgcolour="red" colour="white">`    
`Paragraph text.`    
`</p>`    

Sometimes setting height doesn't actually set the element height, if you need to use a set height try wrapping the element with a div.  

Here is a list of pretty much all the available elements and the attributes they accept. * indicates that the attribute must be supplied  

div:  
- char (the background character, useful for creating splitters with ‘-‘, for example)  

float, p, h, a:  
- align (text align, accepts: ‘left’, ‘right’ or ‘center’)

input:
- type * (the same as it is in normal HTML, accepts: ‘text’, ‘password’, ‘submit’, 'hidden', 'file')
- name * (same as in normal HTML)
- value (same as in normal HTML)

input (text & password):
- placeholder (placeholder text when the value is empty)
- plcolour (colour of the placeholder text)
- selcolour (colour of selected text)
- selbgcolour (background colour of selected text)

select:
- value (same as in normal HTML, sets selected option [use the option value, not text])

option:
- value (same as in normal HTML, the value when submitted, not the shown text)

a:
- href * (same as normal HTML, doesn’t accept anchor tags yet)
- ulcolour (the link underline colour, accepts all colours and ‘none’)

img:
- src * (same as normal HTML)
- type * (the image format, accepts: ‘nfp’ (or ‘paint’), ‘nft’ or ‘skch’ (or ‘sketch’)

center, br:
- no special attributes

form:
- action (same as HTML)
- method (same as HTML, accepts: ‘post’ and ‘get’)


Some attributes will be explained in greater detail in later sections, but most of them function pretty much identically to HTML.

# Making a Wi-Fi Server  
I'll add this soon, just need to get a few screenies!  

# Creating Links  
Links but the net in internet, the webs in interwebs, and the web in web. In other words, they’re pretty useful.

Links in CCML function pretty much identically to as they do normally, you can use absolute URLs (e.g. http://computercraft.info/forums2/) and relative URLs (e.g. /mypage.ccml or mypage.ccml).

You can’t yet use page anchors, but if there’s demand for them I might add them.

Links also accept the ulcolour attribute. This sets the underline colour of the link, you can also use ‘none’ which will remove the underline completely making the element one pixel high rather than two.

By default links take up 100% width and align to the left, you can use the related attributes to change this.

If you need any other help with links take a look at how HTML links work, they’re almost identical.