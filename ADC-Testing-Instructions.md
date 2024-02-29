# ADC Testing Instructions

Here is a summary of the current functions and the questions you should be able to answer. Pick one or more categories of functions to review and provide feedback on.
Current test build: https://deploy-preview-339--ami-web.netlify.app/

## Review of Deployment Performance

In general, use the blue-colored number links to filter various views.

1. **On which dates did each deployment start and start capturing?**
    - Review the Deployments tab, try showing or hiding additional columns.
    - How many occurrences were detected so far?
    - How many unique species were detected so far?

2. **Were the photos imported to the platform correctly?**
    - Do the date ranges and number of captures seem reasonable?

3. **How long did the camera run each night?**
    - Click on the blue number of Sessions for one of deployments.
    - Sort the sessions by duration.

4. **Did your camera take the photos you expected?**
    - Click on the image icon or blue name of one of the sessions.
    - Use the vertical timeline on the right to advance through some frames.
    - Click the [↻] toggle in the bottom left corner of the image.
    - Click the info icon.
    - Is the timestamp correct?
    - What does the full-size image look like?

5. **Does the vocabulary used make sense?**

## Configuration of Projects & Deployments

1. **What is your project, how many deployments do you have and where are they located?**
    - Edit the title, description, and image for your project if necessary.
    - Feel free to add a new test project.

2. **What Devices, Sites & Storage configurations are registered in your project?**
    - Find the tabs for Devices, Sites & Storage on the Project detail page.
    - TBD: More metadata fields for Sites & Devices.

3. **What Deployments are registered for your project?**
    - View the deployments under the Deployments tab.
    - Update the Site, Device & Location for each deployment.
    - TBD: The true data connection can currently only be configured by a super-admin at this time. The values you enter for a data connection are currently ignored.

4. **Do you have an additional deployment to add?**
    - Optionally create a new deployment.
    - Upload a few sample images in the web browser UI (after saving the Deployment at least once).

## Review of Species Identifications

All visible species & occurrence counts have been thresholded. Only those with a top-1 prediction score ("confidence") of 0.29 or greater are displayed. Except for in the session detail view where you can use the horizontal slider to view detections with any score. TBD: This will be configurable site-wide.

1. **What insects have been detected by your project's deployments?**
    - Click on the Species tab to see a summary of the unique species captured.
    - Click on a species image or name to see all occurrences predicted to be that species.
    - Click on an occurrence to see all detections which have been grouped into that occurrence.
    - Click on a detection image to see the detection in context of where it was originally captured (in the session detail view).
    - To get back to the occurrence detail view, click on the name of a highlighted moth in the session detail view.

2. **Which species are correct?**
    - Click on the Agree button.
    - View the Identifications history by opening the occurrence details and click on the Identifications tab.

3. **Which species identifications are incorrect?**
    - Verify some of the classifications in the Occurrences tab.
    - Use the <!> Shield icon to suggest a new ID.
    - Search for another species, a more general taxonomic level (family, tribe, genus), or search for "Not a Lepidoptera" and "Not Identifiable".

## User management

1. **Can you create or update a user?**
    - Create a new account if need be.
    - Review the verification email in your inbox.
    - Login with new credentials.
    - Update your name & profile icon.