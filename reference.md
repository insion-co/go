# Reference
<details><summary><code>client.ModerateARecord(request) -> *insion.ModerateResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create or update a record and return its moderation result immediately.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &insion.ModerateRequest{
        ClientID: "clientId",
        Name: "name",
        Entity: "entity",
        Content: &insion.Content{
            String: "content",
        },
    }
client.ModerateARecord(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**passthrough:** `*bool` — Moderate without persisting the record's name or content, or the user's email, name, or username.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.IngestARecord(request) -> *insion.IngestRecordResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create or update a content record for asynchronous moderation. Results are delivered through webhook events when moderation is performed.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &insion.RecordInput{
        ClientID: "clientId",
        Name: "name",
        Entity: "entity",
        Content: &insion.Content{
            String: "content",
        },
    }
client.IngestARecord(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `insion.IngestRecordRequest` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.DeleteARecord(request) -> *insion.SuccessResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Remove a record from the moderation system by its client ID.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &insion.DeleteAPIV1IngestRequest{
        ClientID: "clientId",
    }
client.DeleteARecord(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**clientID:** `string` — Your unique identifier for the record.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.IngestAUser(request) -> *insion.IngestUserResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create or update a user without ingesting a record.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &insion.UserInput{
        ClientID: "clientId",
    }
client.IngestAUser(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `*insion.UserInput` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.ListRecords() -> *insion.ListRecordsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

List the records belonging to the authenticated organization.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &insion.GetAPIV1RecordsRequest{}
client.ListRecords(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**limit:** `*int` — Maximum number of items to return.
    
</dd>
</dl>

<dl>
<dd>

**startingAfter:** `*string` — Return items after this Insion ID. Cannot be used with ending_before.
    
</dd>
</dl>

<dl>
<dd>

**endingBefore:** `*string` — Return items before this Insion ID. Cannot be used with starting_after.
    
</dd>
</dl>

<dl>
<dd>

**clientID:** `*string` — Filter by your record identifier.
    
</dd>
</dl>

<dl>
<dd>

**user:** `*string` — Filter by Insion user ID.
    
</dd>
</dl>

<dl>
<dd>

**entity:** `*string` — Filter by record entity.
    
</dd>
</dl>

<dl>
<dd>

**status:** `*insion.GetAPIV1RecordsRequestStatus` — Filter by moderation status.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.RetrieveARecord(RecordID) -> *insion.RecordResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve one record by its Insion record ID.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &insion.GetAPIV1RecordsRecordIDRequest{
        RecordID: "recordId",
    }
client.RetrieveARecord(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**recordID:** `string` — Insion record ID.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.ListUsers() -> *insion.ListUsersResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

List the users belonging to the authenticated organization.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &insion.GetAPIV1UsersRequest{}
client.ListUsers(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**limit:** `*int` — Maximum number of items to return.
    
</dd>
</dl>

<dl>
<dd>

**startingAfter:** `*string` — Return items after this Insion ID. Cannot be used with ending_before.
    
</dd>
</dl>

<dl>
<dd>

**endingBefore:** `*string` — Return items before this Insion ID. Cannot be used with starting_after.
    
</dd>
</dl>

<dl>
<dd>

**clientID:** `*string` — Filter by your user identifier.
    
</dd>
</dl>

<dl>
<dd>

**email:** `*string` — Filter by user email.
    
</dd>
</dl>

<dl>
<dd>

**status:** `*insion.GetAPIV1UsersRequestStatus` — Filter by user action status.
    
</dd>
</dl>

<dl>
<dd>

**user:** `*string` — Filter by Insion user ID.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.RetrieveAUser(UserID) -> *insion.UserResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve one user by its Insion user ID.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &insion.GetAPIV1UsersUserIDRequest{
        UserID: "userId",
    }
client.RetrieveAUser(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userID:** `string` — Insion user ID.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.CreateAnAppeal(UserID, request) -> *insion.CreateAppealResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create an appeal for a suspended user. Appeals must be enabled for the organization.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &insion.PostAPIV1UsersUserIDCreateAppealRequest{
        UserID: "userId",
        Text: "text",
    }
client.CreateAnAppeal(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userID:** `string` — Insion user ID.
    
</dd>
</dl>

<dl>
<dd>

**text:** `string` — The appeal message.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

