* `/`
  * `Homepage`

* `/login`
  * `SessionForm`

* `/signup`
  * `SessionForm`

* `/users/:userId`  vs. `/members/:id` (on alltrails)
  * `ProfileComponent`

* `/my/profile/edit`
  * `ProfileForm`

* `/trail/country/state/trailName` (on alltrails) vs. `/trail/trailName` vs. `/trail/:trailId
  * `TrailComponent`

* `/park/country/state/parkName` (on alltrails) vs. `/park/parkName` vs. `/park/:parkId
  * `ParkComponent`

* `members/:id/reviews/` (on alltrails) vs. `users/:id/reviews`
  * `ReviewIndex` (?)

* `members/:id/reviews/` (on alltrails)
  * `ReviewForm` (? doesn't redirect, pop up for edit)

Bonus: favorited hikes?