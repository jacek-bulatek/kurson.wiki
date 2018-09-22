## Someone asked me to review their code, what now? ##

1. Go to github.com/jacek-bulatek/kurson, open "Pull requests" tab and choose pull request you were assigned to review.

2. Choose "Files changed" subtab as shown on the picture.

![](https://raw.githubusercontent.com/jacek-bulatek/images/master/review.png)

3. Click "Review changes" button and start the review. Remember, that whoever pushed this code, has already ran Continous Integration build, or tested this code on his machine, so do not look for syntax error. If commit Author did not provide proper changes description in commit message or you have any doubts about the code, feel free to ask as many questions as you like.

4. After successful and passed review, it is time for reviewer to merge the code by clicking "squash and merge" button. Remember to change commit message by adding 'resolves <issue_number>' at the end of first line.

5. When merge is done go to "Projects" tab and move reviewed task from "Under review" to "Under tests" or "Done" depending on corresponding work flow.