The fields you can use are:

- ID
- Name
- InternalName
- DateCreated
- TotalAvailablePlaces
- Reward
- CanAutoReview
- Desc
- EstimatedCompletionTime
- MaximumAllowedTime
- CompletionURL
- ExternalStudyURL
- PublishedAt
- StartedPublishingAt
- AwardPoints
- PresentmentCurrencyCode
- Status
- AverageRewardPerHour
- DeviceCompatibility
- PeripheralRequirements
- PlacesTaken
- EstimatedRewardPerHour
- Ref
- StudyType
- TotalCost
- PublishAt
- IsPilot
- IsUnderpaying

You can run the command like:

```shell
prolificli study list --non-interactive --fields="ID,Name,Status,Reward,PlacesTaken"
```

There is _some support_ for the following fields (but this needs more work):

- EligibilityRequirements
- Researcher