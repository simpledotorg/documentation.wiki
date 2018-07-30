## Status of cards and corresponding definitions

### Start
- Click on "Start" when you start working on a story
- [Design] Click on "Start" when you start working on the design for a story

### Finish 
- Click on "Finish" when you have finished working on the story (code complete + unit tests passed). 
- This indicates that the story is "waiting for PR review"
- [Design] Click on "Finish" when you have completed the design for a story 

### Deliver
- Click on "Deliver" when the PR is reviewed _and_ merged to staging
- [Design] Click on "Deliver" when the designs have been reviewed

### Accept
- Click on "Accept" if QA passed on the staging app
- This indicates that the story is ready for production
- [Design] Engineer to click on "Accept" when the designs can be implemented

### Reject
- Click on "Reject" if QA failed on the staging app 
- Explain why QA failed
- This needs to be fixed and QA'd before it is ready to be pushed to prod
- [Design] Engineer to click on "Reject" if the design cannot be implemented; explain why 

### Restart
- Story was "Reject"ed on QA
- You can "Restart" the story and go through the Finish > Deliver > Accept / Reject cycle once again
- [Design] Click on "Restart" when you start working on the design for a story, go through the Finish > Deliver > Accept/Reject cycle once again