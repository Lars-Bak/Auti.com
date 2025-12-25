## Introduction:
For my final project, I chose to create a website about myself and "twice special."
"Twice special" is a term used to describe the coexistence of giftedness and autism. The website consists of 8 separate pages. The names of the individual pages are:
1. Home
2. Social
3. Cognitive
4. Hyperfocus and Hobby
5. Self-reliance
6. Sensitivity
7. Quiz
8. Disclaimer

The "Media" button takes you to links to my social media pages.
The website as a whole was designed using Bootstrap.
I chose a layout with the following references:


https://getbootstrap.com/docs/5.2/assets/css/docs.css
https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css

Navigating to the pages works via a Navbar collapse system, which redirects the user directly to the selected page. This works as follows:
The button has a link that is activated. This ensures that after selecting the desired page name, the program redirects you via an href.
The main class of li (list item) is then "nav-item." The class for the link is then "nav-link active."
I made the style of the page deliberately clear and not distractible.

The reason for this is symbolic and functional at the same time. I made it readable for people with epilepsy, 
color blindness and other people that cant handle distractable images and videos. 
And to give an expression of the quietness that people with autism want on some circumstances.
The scripts are located in the HTML pages of the functionalities themselves. I didn't create a separate script file for this. 
The design details for the website's functionalities do have their own CSS file.


## The images:
On the first page, titled "home," I tell a little about myself and that I have autism combined with high intelligence. 
The page also features a photo of me during my vacation to Florida. I'm sitting tailor-made on the Universal Studios golf course. 
When you click on the photo, the screen is filled with the image. Below the photo is a description.
You can make the image smaller by clicking the cross.

The script consists of the following components: mymodel, myImg, img01, caption.
The "Model" component is the background that appears when the image is clicked. 
The new background is gray and transparent. The original page is therefore still visible behind a gray translucent screen. 
The image then becomes part of the model screen. In the CSS file, the image is also referred to as the "content of the model."
The elements of the images are got his by ID and the closeing of the image by his class.

The model also contains a subtitle. The subtitle is referenced as "caption" in the script. The image is enlarged within the new background.
The screen can be closed again using the programmed "close" function. When you hover the mouse over the photo, 
it will appear with a white haze and the mouse will change into a select icon, indicating that you can click on it. 
The opening proces of the photo is visible as an animation that gradually enlarges the photo. Clicking away is done without animation.


## Collapsible bars:
The cognitive page contains a list of components from the principle of the 5 overexitabilities. 
The various components are expandable: emotional, intellectual, imagination, psychom otor, and sensual. 
The list's contents describe the meaning of all five components. 
A collapsible bar system was chosen because some information also contains images and takes up a lot of space.
The ability to collapse and expand the headings makes it clearer and more user-friendly.

The button tag gots the type button and class "collapsible". the deveniotons of it gots the class "content".
That means the conetnt of the page hidden behind the collapsible bars. I puted "br" tages al over the pages
to make the whole web page more readeble. The script of the Collapsible bars are made by java script.
The script uses a for loop and a EventListener. It wil be activate by clicking. the content styledisplay is the type block.
The imiges that can by find inside the bars are implemeted by the same methode as the image on the home page.
I made the collapsible bars clear and neutrol like the rest of the web page.


## Drag/drop fuctionality:
On the page Self reliance, there is a drag and drop fuctionality.
The purpose of the fuctionality is to test somones knowledge about the old ASS spectrum.
The 3 old variants are PDD-NOS, Asparger and Classic. 
The user can click on the name of the variant and drag it to the right discription.
this fuctionality was created by several ondrag fuctions. The class is "droptarget". draggable hast to be set on "true"
and it has to be allowd to drop the target. 
There are 6 blocks where you can place the anwers into so it is poseble to move those anwers over from block to block.
If the user want to check there anwers, it is posseble to do so when te user looks beyond te collapsible bar from Below.
The same fuction can be found on the page social as well but whit an other formate.


## Quize:
Lastly I made a quiz page. The questions can be answered using buttons. There are four possible answers for each question.
If a question is answered incorrectly, the answer button turns red and the "Incorrect" message appears below the question. 
If the answer is correct, the button turns green and the "Correct" message appears. 
The buttons can only be reset by refreshing the page or navigating to a different page on the website.
The questions are checked using an if else loop. 
In addition to the word correct, the page also provides an explanation of why this is the correct answer and why the other answers are incorrect.


## Disclaimer:
The disclaimer page is meant to clarify that I am not a scientist and that the website is solely for the purpose of sharing information and gaining inspiration. 
There may be things I see differently than scientists would.
