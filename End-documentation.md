## 1. Installation

Requires .NET 4.5

## 2. Information about the application

### Features

- Login to application with own twitter account
- View twitter homeline feed
- View tweets by specific user from followed users list
- Add and remove categories
- Sort followed accounts to categories
- View twitter feed based on categories

### Unimplemented features

- Currently none. Everything from specifications are implemented

### Architecture

- Application is based on three layer architecture. (UI, BL, DB)

### External libraries

- Unofficial version of TweetSharp library (to communicate with twitter api).
- Newtonsoft's Json.NET library (to serialize and deserialize JSON files).

### Nonfunctional requirements and border conditions

- Twitter api limits creates unsolved border conditions for using the application (Listing followed users with their screennames and profile pictures)

## 3. Screenshots

-

## 4. Required files

- Application will create required files without need of user's interaction.

## 5. Known problems and bugs

- Twitter api limit handlings
- User should not be allowed to be added to same category multiple times
  * if user is the same category multiple times all tweets by that user are shown multiple times

## 6. Improvement ideas for the future

- UI design
- Possibility to remove followed users
- Show feed by category logic could be improved
- Files that application use could be located elsewhere
- General optimization for handling api queries

## 7. Time spent on the project

- Sami: ~51 hours
- Lauri: ~50 hours
- Total: ~101 hours

## 8. Learnings and challenges

- First challenge was to learn to add external library to the project and then use it
- Twitter api has some harsh query limits, which was a problem before structure for databuffering was implemented

## 9. Developers and suggested points for the group

### Developers

- Sami Autio, H8543
- Lauri Mäkinen, H9142

### Points

- Sami: 30
- Lauri: 29
- Total: 59