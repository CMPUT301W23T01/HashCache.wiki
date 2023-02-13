# US 01.01.01
As a player, I want to add new QR codes to my account.

**rationale:** To be able to keep track of scanned QR codes

## Acceptance criteria:

- Shows a “Scan QR code” button on the bottom of the UI.
- When the button is clicked, a new activity is displayed where the camera is activated, and a rectangle can be seen on the screen indicating the user to position the phone in such a way that the QR code to be taken is inside this rectangle.
- Using ML Kit on Android, parse the barcode and gets its raw value.

## Unknowns
- None

# US 01.02.01
As a player, I want to see what QR codes I have added to my account.

**Rationale:**  Gives the player the ability to see information of QR codes and gives them an idea of what QR codes they are yet to scan.

## Acceptance Criteria:
- Button to go to profile screen 
- List containing all QR Codes
- QR codes added to database

## Unknowns
- If you scan the same code twice. Does the app count how many times you have scanned a code or do all scans have to be unique

# US 01.03.01
As a player, I want to remove QR codes from my account.

**Rationale:** to let the user have only the QR codes he wants in his account. Also to give the user the ability to recollect QR codes.

## Acceptance Criteria 
- An interface to delete QR codes 
- individually
- QR codes are removed from database

## Unknowns
- None

# US 01.04.01
As a player, I want to see my highest and lowest scoring QR codes.

**Rationale:** To allow the user to see the best and worst QR code they have scanned

## Acceptance Criteria
- Be able to get the max and min of points from the database and get the corresponding QR code
- View to display the max and min QR code

## Unknowns
- None

# US 01.05.01
As a player, I want to see the sum of scores of QR codes that I have scanned.

**Rationale:** To see their total points.

## Acceptance Criteria
- functionality to sum all scores from a user
- A button or other method to bring up total points
- A display to view the total points

## Unknowns
- None

# US 01.06.01
As a player, I want to see the total number of QR codes that I have scanned.

**Rationale:**  To give the user an idea 

## Acceptance Criteria
- functionality to get a count of how many QR codes in the individual user collection in the database.
- Page that display the total

## Unknowns
- None

# US 01.07.01
As a player, I want to see other player’s profiles

**Rationale:** to make the game social and to allow for friendly competition.

## Acceptance Criteria
- Ability to fetch from the database all other user that are not the one currently playing
- Layout to be able to scroll threw everyone profile. 

## Unknowns
- What information can you see of other player's profiles

# US 02.01.01
As a player, I want to be able to scan QR codes and record a photo of the location or object, and the geolocation of the location or object.

**Rationale:** Gives the user the ability to remember where the took a photo. Also could allow other user to get a since where the QR codes are.

## Acceptance Criteria
- Ability to user the camera
- Ability to get the geolocation
- Must be able to store the photo in the database
- Page to allow the user to open the camera and perform this action

## Unknowns
- None

# US 02.02.01
As a player, I want to be able to comment on QR codes.

**Rationale:** Let's people comment on the QR codes. For example if they wanted to make a note about the location they found it. 

## Acceptance Criteria 
- Code to store comments in the database
- Functionality to allow the user to add comments. A button and location to edit text

## Unknowns
- None

# US 02.03.01
As a player, I want to be able to browse QR codes that other players have scanned.

**Rationale:** Gives the user to see what QR codes they still have not scanned. While also seeing what QR codes there friends have scanned

## Acceptance Criteria
- A page to view a profiles QR codes
- Ability to get the QR codes from the database for an individual profile.

## Unknowns
- None

# US 02.04.01
As a player, I want to see that other players have scanned the same QR code.

**Rationale:** Allows the user to see what QR codes are common
## Acceptance Criteria
- functionality to quickly. (QR codes should be sorted so we can quickly check what use have scanned the same QR)
- For each QR code in your profile there must be a way to view each player who has scanned the same QR code.

## Unknowns
- None

# US 02.05.01
As a player, I want QR codes to have a unique human readable name.

**Rationale:** To give each QR code an identifier players can remember.

## Acceptance Criteria
- Functionality to procedural generate human readable names
- Ability to store and see each name

## Unknowns
- None

# US 02.06.01
As a player, I want to see a visual representation of a QR code relatively unique to that QR code.

**Rationale:** Makes the game more fun by giving characteristics to QR codes.

## Acceptance Criteria
- Generate an image that is unique to each QR code. Must exist a one to one mapping from each unique QR code to a unique image.
- Ability to display the image of each corresponding QR code

## Unknowns
- What does relatively mean here does each possible QR code need a unique visual ?

# US 04.01.01
As a player, I want a profile with a unique username and my contact information. 

**Rationale:** Can search for user profiles and gives other players the ability to contact each other.

## Acceptance Criteria
- When making a profile must make sure there name is unique
- Ability to edit and view contact information of the player

## Unknowns
- None

# US 04.02.01
As a player, I do not want to log into my application using a username and password as my device can identify me.

**Rationale:** Gives the user the ability to quickly open up the app

## Acceptance Criteria
- Way to securely identify a device. An save the fact that the device is attach to that account
- Login screen only pops up if player is not currently logged in.

## Unknowns
- None

# US 05.01.01
As a player, I want to search for other players by username

**Rationale:** Can search for user names of people they know from elsewhere.

## Acceptance Criteria
- A search bar
- Functionality to search through the database for players profiles by username

## Unknowns
- None

# US 05.02.01
As a player, I want to search for nearby QR codes by using geolocation.

**Rationale:** Tells the user where to look if they want to find QR codes

## Acceptance Criteria 
- An algorithm to be able to fetch the QR codes from the database. By how large of radius is needed to contain the QR code in a circle. List must be sorted from nearest to farthest
- Display to screen the nearby QR codes.
- Must decide on how far is consider nearby

## Unknowns
- None

# US 06.01.01
As a player, I want to see a map of geo-locations of nearby QR codes.

**Rationale:** Directs the user in where to look for nearby QR codes

## Acceptance criteria
- QR codes must contain there geolocation in the database
- Ability to get the geolocation from the database
- A map view that displays QR codes as pins or icons on the map. At there correct location

## Unknowns
- What map library to use to handle geolocations

# US 07.01.01
As a player, I want to see game-wide high scores of all players.

**Rationale:** Allows people to compete and see who is doing the best at the game

## Acceptance criteria
- Functionality to sort the list of (total scores) or get the sorted list from the database and return the top k high scores
- A leader board screen

## Unknowns
- How many player should we list on the leaderboard

# US 07.02.01
As a player, I want an estimate of my ranking for the highest scoring unique QR code.

**Rationale:** To allow the user to see what is the best unique QR code

## Additional criteria 
- Functionality to determine what QR codes are unique
- Display that shows what QR code out of their list is the highest scoring

## Unknowns
- None

# US 08.01.01
As a player, I don’t want the actual code recorded. E.g., so I can scan and score my vaccine passport.

**Rationale:** To keep the user safe from leaking sensitive information

## Acceptance criteria 
- Database does not store QR code.

## Unknowns
- None

# US 08.02.01
As a player, I want to be able to decline recording geolocation for privacy reasons.

**Rationale:** Player want privacy options

## Acceptance criteria
- Screen to allow user to decline private options
- Every feature that uses privacy has functionality to deal with player who have declined recording

## Unknowns
- None

# US 09.01.01
As an owner, I don’t want to store big images online.

**Rationale:** Small file will decrease repose time and decrease the cost needed to pay for online storage in the database.

## Acceptance criteria
- Functionality to use a compression algorithm that runs before storing the photos 

## Unknowns
- None