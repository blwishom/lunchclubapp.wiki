# Sample State
```
{
   member: { id: 77, name: "Natasha Lyonne", username: "nlyonne", email: "nlyonne@natasha.com", club_id: 14, membertype: "regular"
   },
   club: { id: 14, name: "California Eats Club", location: "Los Feliz, CA" }
   },
   lunches: {
      143: {id: 143, club_id: 14, deal_id: null, name: "Friday 2/5 Lunch", lunch_date: 02-05-2023 12:30 PST, poll_open_date: 01-21-2023 00:00 PST, poll_close_date: 02-03-2023 00:00 PST, confirmed: false, notes: "" },
      138: {id: 138, club_id: 14, deal_id: 78, name: "Friday 1/7 Lunch", lunch_date: 01-07-2023 12:30 PST, poll_open_date: 12-31-2022 00:00 PST, poll_close_date: 01-05-2023 00:00 PST, confirmed: true, notes: "order 3 of the deal. No bacon on 2 of the chicken sandwiches" }
   },
   deals: {
      78: {id: 78, menu: "1 chicken and bacon sandwich, 1 reuben sandwich, 1 veggie avocado sandwich. Feeds 3", price: 29.99, restaurant_id: 67},
      75: {id: 75, menu: "6 spicy carnitas tacos, 2 steak burritos. Feeds 4", price: 39.99, restaurant_id: 167},
      79: {id: 79, items: "2 Chicken Teriyaki, 2 California rolls, 4 Miso Soups, Feeds 4", price: 44.99, restaurant_id: 80}
   },
   poll_options: {
      689: {id: 689, lunch_id: 143, deal_id: 78},
      690: {id: 690, lunch_id: 143, deal_id: 75},
      691: {id: 691, lunch_id: 143, deal_id: 79},
   },
   votes: {
      438: { id: 438, member_id: 77, poll_option_id: 75}
   }
   ...
}
```