## Nomination Registration Process 
01. Get Nomination List
    - Required end points With Description :
      * Get Division List With Nomination
`         elections/:electionId/teams/:teamId/divisions`
02. Candidate Details
    - Required end points With Description :
      * Get Candidate List for particular Nomination 
`         nominations/:nominationId/candidate`
      * Post a particular candidate
`         nominations/candidate`
      * Update a particular candidate
`         candidate/:candidateId`
      * Get a particular candidate
`         nominations/:nominationId/candidates/:candidateId`
      * Delete a particular candidate
`         candidate/:candidateId`
