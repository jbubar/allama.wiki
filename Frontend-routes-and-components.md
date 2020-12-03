* `/`
  * `Splash`


* `/login`
  * `SessionForm`

* `/signup`
  * `SessionForm`

* `/home/:userId`
  * `TaskIndex`
    * `TaskIndexItem`
  * `ProjectIndex`
    * `ProjectIndexItem`

* `/:projectId/list`
  * `ProjectSectionIndex`
    * `ProjectSectionIndexItem`
  * `ProjectFieldIndex`
    * `ProjectFieldIndexItem`
      * `FieldTagIndex`
         * `FieldTagIndexItem`

* `/:projectId/board`
  * `ProjectSectionIndex`
    * `ProjectSectionIndexItem`
  * `ProjectFieldIndex`
    * `ProjectFieldIndexItem`
      * `FieldTagIndex`
         * `FieldTagIndexItem`

* `/:projectId/calendar`
  * `ProjectSectionIndex`
    * `ProjectSectionIndexItem`
  * `ProjectFieldIndex`
    * `ProjectFieldIndexItem`
      * `FieldTagIndex`
         * `FieldTagIndexItem`

* `/:userId/list`
  * `UserTaskIndex`
    * `UserTaskItem`

* `/:userId/calendar`
  * `UserTaskIndex`
    * `UserTaskItem`

**Bonus:**
* `/inbox/:userId`
