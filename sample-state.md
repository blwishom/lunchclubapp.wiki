# Sample State
```
{
   member: { id: 77, name: "Natasha Lyonne", username: "nlyonne", email: "nlyonne@natasha.com",
             club_id: 14, membertype: "regular"
   },

   club: { id: 14, name: "California Eats Club", location: "Los Feliz, CA" }
   },

   lunches: {
      143: { id: 143, club_id: 14, restaurant_id: null, name: "Friday 2/5 Lunch",
             lunch_date: 02-05-2023 12:30 PST, poll_open_date: 01-21-2023 00:00 PST,
             poll_close_date: 02-03-2023 00:00 PST},
      138: { id: 138, club_id: 14, restaurant_id: 78, name: "Friday 1/7 Lunch",
             lunch_date: 01-07-2023 12:30 PST, poll_open_date: 12-31-2022 00:00 PST,
             poll_close_date: 01-05-2023 00:00 PST }
   },

   restaurants: {
      78: {id: 78, name: "The Abbey Food and Bar", address: "692 N Robertson Blvd, West Hollywood, CA"},
      69: {id: 69, name: "NORMS Restaurant", address: "470 N La Cienega Blvd., West Hollywood, CA"},
      91: {id: 91, name: "Wally's Beverly Hills", address: "447 N Canon Dr., Beverly Hills, CA"}
   },

   poll_options: {
      75: { id: 75, lunch_id: 143, restaurant_id: 91 },
      82: { id: 82, lunch_id: 143, restaurant_id: 69 },
      84: { id: 84, lunch_id: 143, restaurant_id: 78 }
   },

   votes: {
      438: { id: 438, member_id: 77, poll_option_id: 75}
   }
   ...
}
```