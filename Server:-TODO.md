1. Detect mounted directories and display individual capacity in the UI
2. Display mounted directories with a special icon
3. If a user changes the password, the JWT should become invalid
4. ~Logout must invalidate the JWT~: [5e23951](https://github.com/thevickypedia/filebrowser/commit/5e23951) & [7f356ae](https://github.com/thevickypedia/filebrowser/commit/7f356ae)
5. ~Add a new API endpoint to terminate all active tokens and call it when user changes password~ - [f4bac54](https://github.com/thevickypedia/filebrowser/commit/f4bac54)