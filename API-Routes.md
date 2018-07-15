* /profile
  * GET: List of user profiles
  * POST: Create new Profile
  * /profile/:id
    * GET: Details for single profile
    * POST: Update Profile
    * PUT/PATCH: Update Profile
    * DELETE: Delete Profile (and user)
* /mentee
  * GET: List of mentees
  * POST: Create new Mentee
* /mentee/:id
  * GET: Details for single mentee
  * POST: Update Mentee
  * PUT/PATCH: Update Mentee
  * DELETE: Delete Mentee model (keeps profile and user)
* /mentor
  * GET: List of mentors
  * POST: Create new Mentor
* /mentor/:id
  * GET: Details for single Mentor
  * POST: Update Mentor
  * PUT/PATCH: Update Mentor
  * DELETE: Delete Mentor model (keeps profile and user)
* /pairing
  * GET: List of Pairings
  * POST: Create new Pairing
* /pairing/:id
  * GET: Details for single Pairing
  * POST: Update Pairing
  * PUT/PATCH: Update Pairing
  * DELETE: Delete Pairing
