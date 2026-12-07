# Code review from Anna

Hi Mollie! Thank you for sharing your notebook with me. It was interesting to see how you approached the assignment with autism as your topic, so here are my thoughts.

**What I like:**
I very much appreciated how clearly your notebook is organised, as every step has its own heading and a short explanation, which made it easy to follow along from finding the files to plotting the histogram. I especially liked the way you located the MRI files, because instead of searching for each file separately, you collected all `.nii` files at once and then sorted them with an `if`/`elif` loop based on their names. I thought this was a smart solution, since it would work just as well for any other concept without changing the code. Your histogram looks very clean too, and it was nice to see you use `fig, ax = plt.subplots()` with your own figure size.

**What could be improved:**
The main thing I would suggest is adding a bit more of your reasoning to the comments. At the moment they mostly describe what each line does, which the code already shows, while the assignment asks for comments that "describe your reasoning briefly". For example, it would be interesting to read why you chose the "plasma" colour map, the cut coordinates (30, 20, 0) and 30 bins for the histogram. Even one short sentence per choice would make a difference, because it helps someone reading your code later understand not only what you did, but also why.

**Minor points:**
- A few typos in the headings and descriptions: "Vizualization" and "Vizualize", "Brian visualization", "funtional", and "an extract" instead of "and extract".
- The author, date and source lines in your first cell will appear on one line unless you add a backslash (`\`) or an empty line between them.
- The two empty cells at the end of the notebook could be removed.

Overall, I think you did a great job, and I enjoyed reading, as well as understanding your work!

Anna
