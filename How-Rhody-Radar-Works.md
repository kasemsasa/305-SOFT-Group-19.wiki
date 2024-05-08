## Thunkable UI Interaction with Firebase Realtime Database (RTDB):

- **Thunkable UI**: Thunkable is a platform for building mobile apps using a drag-and-drop interface. The UI components, such as buttons, text fields, and screens, are designed using Thunkable.
- **Firebase Realtime Database (RTDB)**: Firebase RTDB is a cloud-hosted NoSQL database provided by Google. It stores data as JSON and synchronizes data between clients in real-time. Thunkable UI interacts with Firebase RTDB to retrieve and update data dynamically.

### Interaction Flow:

- Thunkable UI components are connected to Firebase RTDB through API calls or Firebase SDK integration.
- When a user interacts with the Thunkable UI, such as submitting a form or clicking a button, Thunkable sends requests to Firebase RTDB to read or modify data.
- Firebase RTDB processes these requests and updates the data accordingly, which reflects in real-time on the Thunkable UI.

## GitHub Actions Workflow Python Scraping Script:

- **GitHub Actions Workflow**: GitHub Actions is a CI/CD platform provided by GitHub. It allows automating workflows, such as building, testing, and deploying applications.
- **Python Scraping Script**: A Python script is developed to scrape data from external sources. In this case, the script retrieves club and event information from the Campus Labs Engage web apps.
- **Campus Labs Engage Web Apps**: Campus Labs Engage is a platform used by universities and colleges for student engagement. It hosts information about clubs, events, and organizations.

### Firebase RTDB Integration:

- The Python scraping script runs as part of a GitHub Actions workflow.
- The script periodically (daily, in this case) fetches club and event information from the Campus Labs Engage web apps using web scraping techniques.
- Once the data is retrieved, the script integrates with Firebase RTDB to store the scraped information.
- The scraped club and event data is then stored in Firebase RTDB, where it can be accessed and utilized by the mobile app developed using Thunkable.

## Script Purpose and Functionality:

The Python scraping script is designed to gather event information from an RSS feed provided by the University of Rhode Island's involved platform (URInvolved) and store it in a Firebase Realtime Database (RTDB). It utilizes web scraping techniques to extract JSON data from individual event pages, processes this data, and then writes it to Firebase RTDB. Additionally, the script tags events with relevant keywords using a Transformer-based model for improved search and categorization.

## Key Code Snippets:

### Function for Fetching RSS Data:
```python
def fetch_rss_data():
    # Parse the RSS feed
    feed = feedparser.parse("https://urinvolved.uri.edu/events.rss")

    # Prepare response data
    events = []
    for item in feed.entries:
        event = {
            'link': item.link,
        }
        events.append(event)

    return {'events': events}
```

### Function for Scraping JSON Data:
```python
def scrape_json_data(url, index):
    try:
        # Make an HTTP GET request to the URL
        response = requests.get(url)
        response.raise_for_status()  # Raise an error for invalid responses

        # Parse HTML content
        html = response.content
        soup = BeautifulSoup(html, 'html.parser')

        # Find script tags containing JSON data
        script_tags = soup.find_all('script')

        # Iterate through script tags to find JSON data
        for script in script_tags:
            if 'initialAppState' in script.text:
                # Extract JSON data
                json_raw = script.text[25:-1]  # Remove unnecessary characters
                event_info = json.loads(json_raw)
                write_to_firebase(event_info, index)
                break

    except Exception as e:
        print(f"An error occurred while scraping {url}: {e}")
```

### Function for Writing to Firebase:
```python
def write_to_firebase(event_info, index):
    try:
        # Check if event info is None
        if event_info is None:
            print("Event info is None.")
            return

        # Reference to 'events' node in Firebase RTDB
        ref = db.reference('events')  

        # Extract event details from JSON data
        # (Code snippet here)

        # Create a dictionary with the extracted fields
        data = {
            # Data fields here
        }

        # Push data to Firebase with manual key
        ref.child(str(index)).set(data)

        print("Data successfully written to Firebase.\n--------------------------------------")
    except Exception as e:
        print(f"An error occurred while writing to Firebase: {e}")
```

## Overall Interaction Flow:

### Data Retrieval:

- The GitHub Actions workflow triggers the Python scraping script to fetch club and event data from Campus Labs Engage.
- The script collects the data and prepares it for storage.

### Data Storage:

- The Python script interacts with Firebase RTDB to store the retrieved club and event information.

### App Integration:

- The mobile app built using Thunkable UI connects to Firebase RTDB to access the stored club and event data.
- Users interact with the app's UI, which dynamically fetches and displays club and event information from Firebase RTDB.

![image](https://github.com/kasemsasa/305-SOFT-Group-19/blob/e9bd1f0cfd7ef00c3f7cdc91d8e5b9a05803139f/docs/assets/images/Full%20Stack%20Diagram.png)

---

# How to Use

## Welcome Screen

- The Welcome Screen serves as the initial landing page, welcoming users to the application.
- It typically includes branding elements and navigation options to guide users further.
- This screen sets the tone for the application and invites users to proceed.

<img src="https://github.com/kasemsasa/305-SOFT-Group-19/raw/8c64f5137789a56738ad63bc77f1427533aba0b7/docs/assets/images/Screenshot%202024-04-25%20084907.png" alt="Create Screenshot 2024-04-25 084907.png" width="300" height="500">

---

## Sign Up/In Screen
- The Sign Up/In Screen handles user authentication processes.
- It features fields for users to input credentials (email and password) for account creation or login.
- It consists of two main sections: sign up for new users and sign in for existing users.
- Users can choose to sign up for a new account or sign in to an existing one.
- Securely stores user login credentials on the device after successful authentication.
  
## Integration with Firebase for Authentication
- Firebase Authentication manages user authentication, including account creation, sign-in, and password management.
- It validates credentials and authenticates users during sign-up and sign-in processes.
- Provides features such as email verification, password reset, and integration with other Firebase services.
- Ensures secure management and authentication of user account information and email addresses.

<img src="https://github.com/kasemsasa/305-SOFT-Group-19/raw/8c64f5137789a56738ad63bc77f1427533aba0b7/docs/assets/images/Screenshot%202024-05-01%20155636.png" alt="Sign up/in image" width="300" height="500">

---

## Upcoming Events Screen

- The first screenshot showcases all the current upcoming events listed.
- Each event entry includes the title, image, and a portion of the description.
- Users can quickly scan through the list to see what events are upcoming.

Upon clicking an event on the data viewer grid, it opens up a detailed view of the event information:
- The detailed view displays comprehensive information about the selected event.
- It includes the event title, picture, location, in-depth description, start and end times.
- Additionally, there might be a benefits list showcasing the advantages of attending the event (if applicable).
- Users have the option to follow the event, enabling them to receive updates and notifications about it.

<img src="https://github.com/kasemsasa/305-SOFT-Group-19/raw/8c64f5137789a56738ad63bc77f1427533aba0b7/docs/assets/images/Screenshot%202024-05-01%20161342.png" alt="Add events image" width="300" height="500">

<img src="https://github.com/kasemsasa/305-SOFT-Group-19/raw/8c64f5137789a56738ad63bc77f1427533aba0b7/docs/assets/images/Screenshot%202024-05-01%20162704.png" alt="Create Screenshot 2024-05-01 162704.png" width="300" height="500">

---

## Clubs & Orgs Screen

- The first screenshot showcases all the current campus clubs and organizations.
- Each club or organization entry includes the title, image, and a portion of the description.
- Users can quickly scan through the list to see what clubs and organizations are offered on campus.

Upon clicking a club or organization on the data viewer grid, it opens up a detailed view of the information:
- The detailed view provides comprehensive information about the selected club or organization.
- It includes the title, picture, location, in-depth description, and external links to the club/org's social media and website, if available.
- Users have the option to email organization executives directly from the detailed view, allowing them to inquire and learn more about interested organizations.
- Additionally, users can follow the club or organization, enabling them to receive updates and notifications.

<img src="https://github.com/kasemsasa/305-SOFT-Group-19/blob/a5232f2469075445cf1324d7776679bb0b710978/docs/assets/images/clubs%20and%20orgs%20screenshot.png" alt="clubscreen" width="300" height="500">

<img src="https://github.com/kasemsasa/305-SOFT-Group-19/blob/a5232f2469075445cf1324d7776679bb0b710978/docs/assets/images/clubs%20and%20orgs%20detailed%20view%20screenshot.png" alt="clubscreen detailed view" width="300" height="500">

<img src="https://github.com/kasemsasa/305-SOFT-Group-19/raw/8c64f5137789a56738ad63bc77f1427533aba0b7/docs/assets/images/Screenshot%202024-05-05%20205805.png" alt="Screenshot 2024-05-05 205805.png" width="300" height="500">

---

## Following Screen

- This screen displays all the events and organizations that the user is currently following.
- Users can see a list of followed events showing the title and start time of each event.
- Additionally, there is a horizontal list of followed organizations with their photos.

<img src="https://github.com/kasemsasa/305-SOFT-Group-19/raw/8c64f5137789a56738ad63bc77f1427533aba0b7/docs/assets/images/Screenshot%202024-05-05%20204339.png" alt="Create Screenshot 2024-05-05 204339.png" width="300" height="500">

### Events:

- Clicking on an event brings up a detailed view similar to the one from the upcoming event screen.
- The detailed view includes comprehensive information about the selected event, such as title, picture, location, in-depth description, and start time.
- Unlike the upcoming event screen, the detailed view on this screen includes an unfollow button. This button allows users to stop following the event if they no longer wish to receive updates.
- The detailed view also includes a share button, which enables users to share event information with their friends. The share text includes the event's title, start time, and a link to our website web application.

Recipients of the message can click on the link to access our working Rhody Radar web application on our repo page.

#### Sample Share Text:  
<be>*"Hey! Check out Senior Send-Off Banquet!<br>When: 2024-05-14 18:00:00.<br>You can go here for more information: https://kasemsasa.github.io/305-SOFT-Group-19/"*

<img src="https://github.com/kasemsasa/305-SOFT-Group-19/blob/a6328842c4df5b35bf2f21b4b34f17b634f2d5d9/docs/assets/images/Screenshot%202024-05-07%20141503.png" alt="Following events detailed" width="300" height="500">

### Organizations:

- Clicking on a followed organization reveals a detailed view of upcoming events hosted by that specific organization, if any.
- If there are no upcoming events, users can still click on any external links to social media or websites associated with the organization to learn more about possible upcoming events.

<img src="https://github.com/kasemsasa/305-SOFT-Group-19/blob/0a7a197b5374a7e8ce4a058674add31a1df1b661/docs/assets/images/Screenshot%202024-05-07%20140920.png" alt="Following org detailed" width="300" height="500">

---

## Setting Screen
- This screen allows users to review their account details at a glance.

### Account Information:

- The Setting Screen displays account information such as email and password.
- For security reasons, the password is displayed in a masked format, showing only the first letter followed by asterisks (e.g., "p*****").
- Users can perform several actions from this screen:

### Action Buttons:

- **Reset Password**: Users can initiate the password reset process by clicking this button. It provides a convenient way to update their password securely.
- **Sign Out**: Clicking this button logs the user out of their account, providing a quick way to end their session.
- **Reset Student Events**: This button allows users to reset their student events, effectively deleting all user-followed events.
- **Reset Orgs**: Similar to resetting student events, this button deletes all followed organizations, clearing the user's list of followed clubs and organizations.

### Navigation:

- Below the action buttons, a navigation bar allows users to navigate back to different feeds:
  - **Events**: Takes users back to the main event feed screen.
  - **Clubs**: Navigates users to the club feed screen, where they can explore clubs and organizations.
  - **Following**: Directs users to the following feed screen, where they can see a list of events and organizations they are currently following.

<img src="https://github.com/kasemsasa/305-SOFT-Group-19/raw/8c64f5137789a56738ad63bc77f1427533aba0b7/docs/assets/images/Screenshot%202024-05-05%20203112.png" alt="Create Screenshot 2024-05-05 203112.png" width="300" height="500">


