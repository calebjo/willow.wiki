## Organization for Frontend Components:
* Root
  * App
    * `NavTopBar`
      * `NavLinks`
      * `UserIcon`
    * `Footer`

## If not logged in:
* `/`
  * `SplashContent`
    * `LoginHeader`
## Either:
* `/top_nav/`
* `/mywillow/homes` (when a user clicks "Buy", searches for properties for sale)
  * `/mywillow/homes/for_rent` (when a user clicks "Rent", searches for properties for rent)
  * `SearchOptionsBar`
    * `SearchBar`
    * `SearchOptions`
  * `Map`
  * `PropertiesIndex`
    * `PropertiesIndexItem`
## If logged in:
* `/mywillow/SavedHomes` (loads the `properties` that a user has saved)
  * `PropertiesIndex`
* `/mywillow/searches` (loads the `searches` that a user has saved)
  * `SearchesIndex`
* `/mywillow/account` (loads a user's account data for viewing and editing)
  * `AccountSettingTab`
* `/mywillow/renting` (opens up a search box page for just rentals)
  * `PropertiesIndex` (only rental properties)

## Modals:
* sign up
* sign in