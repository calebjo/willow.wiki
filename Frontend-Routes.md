## Organization for Frontend Components:
* Root
  * App
    * `NavTop`
      * _Links and logo here, not components_
      * `UserInfo`
    * `SplashContent`
      * `SplashSearch`
        * `SearchBar`
      * `LinkCard`
    * `Footer`

## If not logged in:
* The `UserInfo` in `NavTopBar` will be replaced by a sign in link (same component).

## Either:
* `/mywillow/homes` (when a user clicks "Buy", searches for properties for sale)
  * `/mywillow/homes/for_rent` (when a user clicks "Rent", searches for properties for rent)
  * `SearchOptionsBar`
    * `SearchBar`
    * `SearchOptions`
  * `Map`
  * `PropertiesIndex`
    * `PropertiesIndexItem`
* _NOTE: The components displayed are identical between /mywillow/homes and /mywillow/homes/for_rent. The /for_rent route will only affect the search._
## If logged in:
* `/mywillow/SavedHomes` (loads the `properties` that a user has saved)
  * `PropertiesIndex` _(different class name than map for different styling)_
    * `PropertiesIndexItem`
* `/mywillow/searches` (loads the `searches` that a user has saved)
  * `SearchesIndex`
    * `SearchesIndexItem`
* `/mywillow/account` (loads a user's account data for viewing and editing)
  * `AccountSettingTab`
* `/mywillow/renting` (opens up a search box page for just rentals)
  * `PropertiesIndex` (only rental properties)
    * `PropertiesIndexItem`

## Modals:
* sign up
* sign in