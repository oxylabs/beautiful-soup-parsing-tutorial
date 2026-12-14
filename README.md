# Using Python and Beautiful Soup to Parse Data: Intro Tutorial


[![Oxylabs promo code](https://raw.githubusercontent.com/oxylabs/product-integrations/refs/heads/master/Affiliate-Universal-1090x275.png)](https://oxylabs.io/pages/gitoxy?utm_source=github&utm_medium=referral&utm_content=beautiful-soup-parsing-tutorial&utm_campaign=banner&groupid=877)

<a href="https://oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=beautiful-soup-parsing-tutorial&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/🚀_Get_Started-FF6B35?style=for-the-badge" alt="Get started"></a>
<a href="https://developers.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=beautiful-soup-parsing-tutorial&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/📚_Documentation-4A90E2?style=for-the-badge" alt="Documentation"></a>
<a href="https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=beautiful-soup-parsing-tutorial&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/📊_Dashboard-2EA44F?style=for-the-badge" alt="Dashboard"></a>
<a href="https://discord.gg/Pds3gBmKMH"><img src="https://img.shields.io/badge/💬_Discord-5865F2?style=for-the-badge" alt="Discord"></a>
<a href="https://www.youtube.com/@oxylabs"><img src="https://img.shields.io/badge/▶️_YouTube-FF0000?style=for-the-badge" alt="YouTube"></a>

- [What is Beautiful Soup?](#what-is-beautiful-soup)
- [Practical use cases](#practical-use-cases)
- [Why choose Oxylabs?](#why-choose-oxylabs)
- [FAQ](#faq)
- [Learn more](#learn-more)
- [Contacts](#contacts)

## What is Beautiful Soup?

Beautiful Soup is a Python library that turns an HTML or XML document into a tree of objects you
can search. It does not fetch anything and it does not render anything — you hand it markup, and
it gives you a structure where `soup.find('h2')` or `soup.find_all('li')` returns elements rather
than text you have to pick apart with a regular expression.

Its distinguishing feature is tolerance. Real pages are full of unclosed tags, duplicate
attributes and markup no standard would accept, and Beautiful Soup parses them anyway, which is
why it remains the usual first choice for parsing scraped pages. This tutorial works through it on
a small sample document, so each method's output is easy to follow before you point it at
something larger.

## Installing Beautiful Soup

```bash
pip install BeautifulSoup4
```

## Getting started

A sample HTML file will help demonstrate the main methods of how Beautiful Soup parses data. This file is much more simple than your average modern website, however, it will be sufficient for the scope of this tutorial.

```html
<!DOCTYPE html>
<html>
    <head>
        <title>What is a Proxy?</title>
        <meta charset="utf-8">
    </head>

    <body>
        <h2>Proxy types</h2>

        <p>
          There are many different ways to categorize proxies. However, two of   
 the most popular types are residential and data center proxies. Here is a list of the most common types.
        </p>

        <ul id="proxytypes">
            <li>Residential proxies</li>
            <li>Datacenter proxies</li>
            <li>Shared proxies</li>
            <li>Semi-dedicated proxies</li>
            <li>Private proxies</li>
        </ul>

    </body>
</html>
```

## Traversing for HTML tags

First, we can use Beautiful Soup to extract a list of all the tags used in our sample HTML file. For this, we will use the soup.descendants generator.

```python
from bs4 import BeautifulSoup

with open('index.html', 'r') as f:
    contents = f.read()

    soup = BeautifulSoup(contents, features="html.parser")

    for child in soup.descendants:

        if child.name:
            print(child.name)
```

After running this code (right click on code and click “Run”) you should get the below output:

```html
html
head
title
meta
body
h2
p
ul
li
li
li
li
li
```

What just happened? Beautiful Soup traversed our HTML file and printed all the HTML tags that it has found sequentially. Let’s take a quick look at what each line did.

```python
from bs4 import BeautifulSoup
```

This tells Python to use the Beautiful Soup library.

```python
with open('index.html', 'r') as f:
    contents = f.read()
```

And this code, as you could probably guess, gives an instruction to open our sample HTML file and read its contents.

```python
    soup = BeautifulSoup(contents, features="html.parser")
```

This line creates a BeautifulSoup object and passes it to Python’s built-in BeautifulSoup HTML parser. Other parsers, such as lxml, might also be used, but it is a separate external library and for the purpose of this tutorial the built-in parser will do just fine.

```python
    for child in soup.descendants:

        if child.name:
            print(child.name)
```

The final pieces of code, namely the soup.descendants generator, instruct Beautiful Soup to look for HTML tags and print them in the PyCharm console. The results can also easily be exported to a .csv file but we will get to this later.

## Getting the full content of tags

To get the content of tags, this is what we can do:

```python
from bs4 import BeautifulSoup

with open('index.html', 'r') as f:
    contents = f.read()

    soup = BeautifulSoup(contents, features="html.parser")

    print(soup.h2)
    print(soup.p)
    print(soup.li)
```

This is a simple instruction that outputs the HTML tag with its full content in the specified order. Here’s what the output should look like:

```html
<h2>Proxy types</h2>
<p>
          There are many different ways to categorize proxies.  However, two of the most popular types are residential and data center proxies. Here is a list of the most common types.
        </p>
<li>Residential proxies</li>
```

You could also remove the HTML tags and print text only, by using, for example:

```python
    print(soup.li.text)
```

Which in our case will give the following output:

```html
Residential proxies
```

Note that this only prints the first instance of the specified tag. Let’s continue to see how to find elements by ID or using the find_all method to filter elements by specific criteria.

## Using Beautiful Soup to find elements by ID

We can use two similar ways to find elements by ID:

```python
    print(soup.find('ul', attrs={'id': 'proxytypes'}))
```

or

```python
    print(soup.find('ul', id='proxytypes'))
```

Both of these will output the same result in the Python Console:

```html
<ul id="proxytypes">
<li>Residential proxies</li>
<li>Datacenter proxies</li>
<li>Shared proxies</li>
<li>Semi-dedicated proxies</li>
<li>Private proxies</li>
</ul>
```

## Finding all specified tags and extracting text

The find_all method is a great way to extract specific data from an HTML file. It accepts many criteria that make it a flexible tool allowing us to filter data in convenient ways. Yet for this tutorial we do not need anything more complex. Let’s find all items of our list and print them as text only:

```python
   for tag in soup.find_all('li'):
        print(tag.text)
```

This is how the full code should look like:

```python
from bs4 import BeautifulSoup

with open('index.html', 'r') as f:
    contents = f.read()

    soup = BeautifulSoup(contents, features="html.parser")

    for tag in soup.find_all('li'):
        print(tag.text)
```

And here’s the output:

```
Residential proxies
Datacenter proxies
Shared proxies
Semi-dedicated proxies
Private proxies
```

## Exporting data to a .csv file

```bash
pip install pandas
```

Add this line to the beginning of your code to import the library:

```python
import pandas as pd
```

Going further, let’s add some lines that will export the list we extracted earlier to a .csv file. This is how our full code should look like:

```python
from bs4 import BeautifulSoup
import pandas as pd

with open('index.html', 'r') as f:
    contents = f.read()

    soup = BeautifulSoup(contents, features="html.parser")
    results = soup.find_all('li')

    df = pd.DataFrame({'Names': results})
    df.to_csv('names.csv', index=False, encoding='utf-8')
```

What happened here? Let’s take a look:

```python
    results = soup.find_all('li')
```

This line finds all instances of the `<li>` tag and stores it in the results object.

```python
    df = pd.DataFrame({'Names': results})
    df.to_csv('names.csv', index=False, encoding='utf-8')
```

## Practical use cases

| Use case | What it shows |
| --- | --- |
| Installing and loading | Beautiful Soup installed and pointed at an HTML document |
| Traversing tags | Moving through the tree by tag name to reach the element you want |
| Reading content | The full contents of a tag, including its nested children |
| Finding by ID | A single element located with `find` and an `id` attribute |
| Finding all matches | `find_all` collecting every matching tag and extracting its text |
| Exporting | Parsed values written to a `.csv` file for use elsewhere |

## Why choose Oxylabs?

- **Access handled for you:** JavaScript rendering, proxy rotation and traffic challenges are the service's problem, not your code's.
- **Built for scale:** the same infrastructure behind millions of daily requests, with a 195+ country proxy pool underneath.
- **Output you can use:** Markdown, HTML, structured JSON or a screenshot, chosen per request.
- **Pay for results, not attempts:** you are charged for successfully delivered results — see [pricing](https://oxylabs.io/products/web-api/scrape/pricing?utm_source=github&utm_medium=referral&utm_content=beautiful-soup-parsing-tutorial&groupid=877).
- **Support around the clock:** 24/7 support, trusted by 15,000+ clients globally.

To evaluate our products before purchasing, you may request a free trial by submitting an inquiry. Free trials are subject to approval and involve no upfront commitment.

## FAQ

### Does Beautiful Soup download pages?

No. It parses markup you already have. Pair it with `requests` for the fetching, or with [Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=beautiful-soup-parsing-tutorial&groupid=877) when the page needs rendering or the collection has to run at scale.

### `find` or `find_all` — which do I need?

`find` returns the first match or `None`; `find_all` returns a list of every match, empty if there are none. Use `find` for something that occurs once, such as a page title, and `find_all` for repeated elements such as rows in a listing.

### Which parser should I pass to Beautiful Soup?

`html.parser` ships with Python and needs no installation. `lxml` is faster and more forgiving of broken markup, at the cost of a dependency. For XML, use `lxml-xml` — see [how to parse XML in Python](https://github.com/oxylabs/how-to-parse-xml-in-python).

### Why does my selector return an empty list?

Usually because the element is not in the HTML the server sent. Print the markup Beautiful Soup actually received before trusting the selector — if the page builds itself in the browser, the tag you are looking for was never there to find.

### Can I use CSS selectors instead of `find_all`?

Yes — `soup.select('div.price > span')` takes a CSS selector and returns a list. It is often shorter than chained `find_all` calls when the path to an element is deep.

## Learn more

- [Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=beautiful-soup-parsing-tutorial&groupid=877) — managed fetching, rendering and parsing, and its [documentation](https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=beautiful-soup-parsing-tutorial&groupid=877)
- [Beautiful Soup data parsing](https://github.com/oxylabs/web-scraping-data-parsing-beautiful-soup) and [Python web scraping](https://oxylabs.io/blog/python-web-scraping?utm_source=github&utm_medium=referral&utm_content=beautiful-soup-parsing-tutorial&groupid=877)
- [PyQuery](https://github.com/oxylabs/parse-html-pyquery) and [lxml](https://github.com/oxylabs/lxml-tutorial) — the main alternatives
- [Pricing](https://oxylabs.io/products/web-api/scrape/pricing?utm_source=github&utm_medium=referral&utm_content=beautiful-soup-parsing-tutorial&groupid=877)
- [Web scraping tutorials](https://github.com/oxylabs/web-scraping-tutorials) — the full index of Oxylabs tutorial repositories

## Contacts

If you have questions or need support, reach out at [support@oxylabs.io](mailto:support@oxylabs.io), through live chat on the [Oxylabs Dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=beautiful-soup-parsing-tutorial&groupid=877), or join our [Discord community](https://discord.gg/Pds3gBmKMH). You can also watch on [YouTube](https://www.youtube.com/@oxylabs) and follow Oxylabs on [GitHub](https://github.com/oxylabs). For enterprise inquiries, contact your dedicated account manager.
