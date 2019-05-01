***
## User Component

#### Table
* `data-target="#user-change-modal"` refers to the modal at the bottom of HTML page. When a row is clicked on, it brings up a modal designed to change user roles, as well as activate or deactivate User accounts.
* `(click)="setUser(user.id, user.firstName, user.lastName, user.email, user.role, user.active)` gets user data from the row that was clicked on. Saves it to `userId`, `accntFirstName`, `accntLastName`, `accntEmail`, `accntRole`, `accntActive`

### Change Account Modal

#### Body
* Displays Name and email, using string interpolation.
* Role Dropdown select is 2-way data-bound to `accntRole`(String). Values are 'ADMIN', 'TRAINER', 'DRIVER', 'RIDER'.
* Activate/Deactivate dropdown select two-way data bound to `accntActive` (String). Possible values: 'ACTIVE', 'DISABLED'.

#### Footer
* Cancel: data-dismiss="modal" closes modal when clicked.
* Submit: onClick calls `changeRole()` Change role calls `makeAdmin()`, `makeTrainer()`, `makeDriver()`, or `makeRider()` depending on value of `accntRole`.
