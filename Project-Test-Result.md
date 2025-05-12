### TEST RESULTS

| TC ID              | Feature/Subfeature   | Priority | Description                                                  | Result |
|--------------------|----------------------|----------|--------------------------------------------------------------|--------|
| GAM.POINTS.01      | Tag Counting         | High     | User tags 1 song, verify point increment                    | Pass   |
| GAM.LBD.01         | Leaderboard Display  | Medium   | Leaderboard shows user’s rank after tagging                 | Pass   |
| FORM.REG.01        | Required Fields      | High     | Submit registration form with empty fields, error messages appear | Pass   |
| FORM.REG.02        | Email Format Check   | Medium   | Enter invalid email, system rejects input                   | Pass   |
| FORM.LOGIN.01      | Wrong Credentials    | High     | Try to login with wrong password, system displays error     | Pass   |
| FORM.INVALID.01    | Prevent Double Submit| Medium   | Rapid double-click on submit only sends one request         | Pass   |
| GUI.STRT_BTN.01    | Start Tagging Page   | High     | Open homepage, click 'Start Tagging' button                 | Pass   |
| GUI.SUB_BTN.01     | Submit Emotion Tag   | High     | Select emotion and click submit while listening             | Pass   |
| GUI.MUSIC_BTN.01   | Music Playback       | High     | Play, pause, skip, and return music controls                | Pass   |
| GUI.NAV.01         | Navigation Function  | High     | Click each nav bar item and verify redirection              | Pass   |
| ADM.USR.01         | Deactivate Account   | High     | Admin disables user and test login fails                    | Pass   |
| ADM.STATS.01       | View Tagging Stats   | High     | Access analytics and confirm data chart                     | Pass   |
| ADM.REV_TAGS.01    | Review Tag Logs      | Medium   | Admin filters and views historical tags                     | Pass   |
| GEN.POINTS.01      | Point System         | High     | Tag a music and verify points increase                      | Pass   |
| GEN.LEADERBOARD.01 | Leaderboard View     | Medium   | Check if users are ranked based on points                   | Pass   |
| ADM.PANEL.01       | Admin Navigation     | High     | Admin can access Dashboard, Users, Musics                   | Pass   |
