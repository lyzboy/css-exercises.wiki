# Flex Exercises
This section overviews what was learned, or what could use additional research within each lesson.



## Exercise 06 flex-layout
With lesson 06, we had to apply flex styles a landing page that was in the style of TOPs theme. Once thing that did stand out to me was my lack of use of the flex-grow/flex-shrink properties. The issue is not with correct placement of elements in the layout, but more...could less code be used **IF** they were utilized more often.

Another topic I noticed is that in the solution file, it seems that the contributor utilized *type selectors* more than *class selectors*. I understand that there are many ways to complete the task, but I opted to utilize the existing classes that where in the **HTML** file. I also utilize descendant selectors for most of the times that I did reference *type selectors*. The reason for this is to prevent styling issues that my arise if the page was expanded and in the case that other pages where added. If I used only type selectors, any additional pages that might be created and utilize the `style.css` file would have their elements (`<ul>`, etc.) now matching the style meant for the home page.


## Exercise 07 flex-layout-2
In lesson 07, the task task was to "copy" a layout presented in an image with some specified requirements. Again, in this lesson, I chose to utilize class selectors with combinations of descendant type selectors, as I feel this better aligns with the principals of not creating issues later if different types are added. The layout of the page meets the requirements the same, but with future coding kept in-mind.