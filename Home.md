Welcome to the After-Cake wiki!

AS OF 1/2/22 UPLOADS WORKING COMPONENTS INCLUDE: 
    - LOGIN (WITH PREPOPULATED TEST UER)
    - FRIEND PAGE SHOWS ALL FRIENDS IN DATABASE
    - GIFT PAGE SHOWS ALL GIFTS IN DATABASE
    - LOGOUT GOES BACK TO LOGIN SCREEN

//TODO - 1/2/22

********************************************************************************************************************************
                                                    DATABASE UPDATES
********************************************************************************************************************************
    1) UPDATE DATABASE WITH FOREIGN KEYS
           A) FRIENDS(FK) FOR USERS
           B) USER(FK) AND GIFT(FK) FOR FRIENDS
           C) FRIENDS(FK) FOR GIFTS
********************************************************************************************************************************
                                                      FRONTEND UPDATES
********************************************************************************************************************************
     1) UPDATE FRONT END TO PULL ASSOCIATED FRIENDS FOR EACH USER, AND ASSOCIATED GIFTS FOR EACH FRIEND
     2) UPDATE LINK FOR GIFTS TO BE CLICKABLE AND OPEN LINK IN NEW TAB
     3) ALLOW USERS TO UPLOAD PHOTOS FOR THEIR OWN PROFILE AND FOR THEIR FRIENDS
                       ***********************
                       * SIGNUP/SIGNIN STUFF *
                       ***********************
     4) ADD SIGNUP BUTTON WHICH ADDS USER TO DATABASE, AND AUTHENITCATES USER TO ENSURE EMAIL/USERNAME ISN'T ALREADY TAKEN
     5) AUTHENTICATE USERS FROM DATABASE WHEN SIGNING IN
     6) ADD SEARCHING FOR FRIENDS AND GIFTS
                       ***************************
                       * PAGE ORGANIZATION STUFF *
                       ***************************
     7) ORGANIZE FRIENDS PAGE TO DISPLAY FRIENDS IN ORDER OF UPCOMING BIRTHDAYS
     8) ADD COUNTDOWN FEATURE TO FRINEDS' BIRTHDAYS 
           A) ON FRIENDS PAGE ONLY SHOW COUNTDOWN FOR NEXT FRIEND'S BIRTHDAY
           B) WHEN LOOKING AT GIFT PAGE FOR EACH FRIEND SHOW COUNTDOWN TO THAT SPECIFIC FRIEND'S BIRTHDAY