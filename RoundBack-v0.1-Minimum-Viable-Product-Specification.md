# Features
* MasterServer
  * Schedule backup jobs
    * Core Class objects needed 
      * ~~BackupJobSchedule~~
      * ~~BackupJob~~
      * ~~BackupItem~~
      * ~~ClientEndpoint~~
      * ~~StorageEndpoint~~
    * Maintain db of backups and backup items
    * Authorization
      * Objects needed
        * ~~User~~
        * ~~Session~~
      * Uuid tokens generated at auth
      * Ability to check uuid token and time them out
  * Authentication
    * Name and pass pairs stored in the db
  * Permissions And metadata
* StorageServer
  * Objects needed
    * Core
      * ~~Media~~
  * Store backup items to virtual tape image
  * Authorization
* ClientCli
  * Send backup items for back
  * Receive backup items for restore
  * Capture permissions (Linux, Mac)
* AdminCli (possibly part of client?)
  * Communicate with the master
* Core (shared)
  * ~~NetIO~~
  * ~~BackupJobSchedule~~
  * ~~BackupJob~~
  * ~~BackupItem~~
  * ~~NetEnpoint~~
    * ~~ClientEndpoint~~
    * ~~StorageEndpoint~~
    * ~~MasterEndpoint~~






# Descoped:
* Client GUI
* ACLs
* Security Contexts
* Preserving m/a/c times
* Capture permissions (windows)
* Core
  * Network Encryption (partially implemented)
  * Storage Encryption (partially implemented)
* Storage
  * Store backup items to tape device (Linux)




