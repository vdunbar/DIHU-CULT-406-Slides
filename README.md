2027-01-25

**Proposed Assigment**

1. Choose a site

- Select a website from the list provided, we'll call these 'collected sites', considering the Internet Archive houses them in 'Collections'.

2. Consider Intellectual Property

- A robots.txt file lists where within a website a crawler should not go. It will sometimes specify individual crawlers, i.e. it may indicate that Google is allowed in, but say Bing is not; this is specified in the 'User-agent:' argument. The archived websites you are using will not have a robots.txt associated with them anymore. Instead, review the robots.txt for the Internet Archive and comment on if you have any concerns about scraping from the Internet Archive considering what you see in this file and comparing the 'Disallow' list with the url of the collected site that you have chosen.
- These websites will not likely have terms of use statements, or similar, that we will have access to. However, you should look for some form of statement as it relates to intellectual property rights and use of the material. Additionally, you should review the terms of use for the Internet Archive. Having done this, first, comment on if you have any concerns about scraping from the Internet Archive in an academic context considering the Internet Archive's terms of use. Second, if you were able to find a statement on the collected that related to intellectual property or re-use of the material there comment on if you have any concerns about scraping that particular site and its content from the Internet Archive in an academic context.

3. Conduct a Scrape

- The goal is to try and identify a change over time in the website
- Using the Internet Archive, select at least 2 historical captures of the website.
- Identify a page on the website that has content that has been modified. This could be contained in a list, a sentence, a paragraph, the body of the site, etc.
- Using the inspection tool, identify how you will capture this content, using an ID or class when possible, an html tag if necessary, ect.
- Modify the template Python script to extract this piece of information. You will need to modify:
   where the script is pointing to, i.e. the url, remembering that we are collecting information for two different time captures of the web page
   what the target of the scrape is, i.e. what ID, class, tag, etc contains the information you want to extract.
  Deliverables
  There are 2 deliverables.

1. A narrative description (max 500 words) that identifies:

- the collection you chose
- your reason for selecting this collection
- what you need to consider as it relates to intellectual property and any concerns you might have about conducting your scrape in an academic context; this should directly reference the robots.txt file and terms of use documentation that you find.
- what element of your chosen collection you decided to track over time with a brief description of why you thought this would be interesting to look at over time
- how you performed the scrape, i.e. what modifications you made to where the script is being pointed and what ID, class, tag, etc you targeted.
- a description of the content actually scraped, i.e. was there a change and what was that change.

2. Your modified Python script, saved as an .ipnby notebook.
