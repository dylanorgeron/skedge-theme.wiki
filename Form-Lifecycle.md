Each form goes through a slightly different process of approval once submitted. The details of each process have been outlined below. Note, this is a document targeted at developers so that they can understand what's happening behind the scenes. It will not be of much use to end users.

## Voice/Channel Form

### Submission

The form begins with the user submitting it. Prior to submission, the form will not appear on the radar of the Coordinator or and Sound Designers, and its `submitted` property will be `0`. Once the form is submitted, several things will happen:

* The form's `submitted` property will be set to `1`, marking it as having been finalized by the user
* A skedge record will be created, with the form's id stored in it, along with the name of the user that submitted the form. 
* The `stage` property of the skedge record will be set to `4`. Skedge records are able to handle multiple types of forms, with each form coming in at a different stage in the skedge record's life cycle. For more information about stages, see the staging and types documentation.(Add link)


### Assignment

Once a form has been submitted, the Coordinator will be able to see it on their homepage. They will be able to view the form's data, and a list of tasks that will need to be completed by the assignee. Selecting a Sound Designer to assign the record to will set the `assigned_to` property on the record to that Sound Designer's username. At this point, the Coordinator will see the form in the 'in progress' list, and the Sound Designer will see the form on their homepage. The stage of the form will not change at this point.

### Processing

When viewing an assigned record, the Sound Designer will be provided a list of tasks to complete. The submitted form's details will be available to them, as well as a button to import the form as a WordPress draft. Clicking that button will generate a post using the info fetched from the form, and then redirect to that page. The Sound Designer will still have to manually approve the page, the import is simply to save them time. Once the new page has been made, they will post the link into an input on the record page. This is to ensure accountability in the case that something was done incorrectly when creating the WordPress page. 

Every time a new WordPress page link is submitted on the form page, a check is done to see if all of that record's tasks are complete. If so, the record is unassigned from the Sound Designer, the user is notified that their form is complete, and the `stage` and `active` properties on the record are set to `0`.



## Podcast Form

### Submission

A podcast form is made up of multiple forms that are tied together by their IDs in a master Skedge record. The first step of the podcast form submission process requires the user to select a channel to publish their podcast on. Users can select from a community channel or an existing channel they are a producer on, or they can submit a new channel. After selecting a channel, the user is prompted to choose the voices that will be heard on the podcast. Again, they are given the choice of selecting from a list of existing voices or submitting details for new voices. 

Once voices have been submitted, the form goes to the coordinator for assignment. The coordinator will be able to see the responsibilities associated with the record when they are choosing a sound member to assign the record to. The coordinator has the save privileges as a sound member, and can assign the record to themselves if they choose to do so.

After a sound member has been assigned, the record will appear on that person's homepage. They will be directed to a page where they can review all of the associated forms, and will be given instructions on how to review the forms and check off that the information has been correctly entered into WordPress. Once they have finished processing all of the forms, the record goes back to the user.

Now that the voices and channel have been confirmed, its time for the user to submit their podcast details. At this point the raw audio file is uploaded, along with the rest of the podcast form. After the form is submitted, the user will be directed back to a page where they can track the form's progress.

The coordinator will now have all of the information that the team will need to begin editing the podcast. Since there is no more information that the team needs from the user, the coordinator can commit to a date for release. The coordinator will see the submitted podcast form on their dashboard, with a link to schedule the podcast. 