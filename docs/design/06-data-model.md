# Shogun Data Model

Shogun keeps data in two databases that work in opposite ways:

- **Server Database (SQLite)** on the owner's hardware is **relational**. Tables are linked by keys and combined with joins, and the database itself enforces the links (foreign keys, cascades, unique rules).
- **Hub Database (Cloud Firestore)** in Google's cloud is a **document** database. It has no joins and no foreign keys, so each document is shaped around the question the app will ask of it.

Both diagrams are written in [DBML](https://dbml.dbdiagram.io/docs/).

---

## Part (a) - Server Database (SQLite)

### What it holds

The Server's own world: libraries and the files in them, what each file turned out to be (a movie, an episode, a track), and the members who can see it, with their progress. Everything about **what's in the library** stays here, because the Hub must never learn it.

The **built** tables match `backend/Shogun.Server/Entities/`, the configuration classes in `Data/Configurations/`, and the initial migration. Column names are the ones EF Core generated, including the join tables EF Core created for many-to-many links (for example `LibraryMember.AllowedLibrariesId`). The **planned** tables come from the roadmap and are drafts.

### Diagram (DBML)

```dbml
Project shogun_server {
  database_type: 'SQLite'
  Note: '''
  The Shogun Server's own database. Built from the EF Core entities and the
  initial migration. Grey tables are planned for later phases.
  '''
}

//////////////////////////////////////////////////////////////
// Enums
//////////////////////////////////////////////////////////////

Enum library_type {
  Movie
  TV
  Music
}

Enum stream_type {
  Video
  Audio
  Subtitle
}

Enum subtitle_type {
  Text
  Image
}

Enum metadata_status {
  Unmatched
  Matched
  ManuallyEdited
}

Enum member_role {
  Owner
  Member
}

Enum member_status {
  Active
  Removed
}

//////////////////////////////////////////////////////////////
// Libraries and files on disk
//////////////////////////////////////////////////////////////

Table Libraries [headercolor: #1168BD] {
  Id integer [pk, increment]
  Name varchar(255) [not null]
  Type library_type [not null, note: 'Movie, TV, or Music. Decides which kind of work its files become. Enforced by the scanner, not the database (Phase 2B Steps 2 and 5).']
  LastScannedAt datetime
  Note: 'A named collection of one type of media, built from one or more folders.'
}

Table LibraryPaths [headercolor: #1168BD] {
  Id integer [pk, increment]
  LibraryId integer [not null]
  Path text [not null, unique, note: 'A folder belongs to one library only']
  Note: 'One folder on disk that belongs to a library.'
}

Table MediaFiles [headercolor: #1168BD] {
  Id integer [pk, increment]
  LibraryPathId integer [not null]
  MovieId integer [null]
  EpisodeId integer [null]
  TrackId integer [null]
  FilePath text [not null, unique]
  FileSize bigint [not null]
  Container text
  DurationSeconds integer
  BitrateKbps integer
  LastModifiedAt datetime [not null]
  IsMissing boolean [not null]
  MissingSince datetime
  Note: '''
  A file the scanner found. Until it's identified, it points at no work.
  CHECK CK_MediaFiles_AtMostOneWork: at most one of MovieId, EpisodeId,
  TrackId is set.
  '''
}

Table MediaStreams [headercolor: #1168BD] {
  Id integer [pk, increment]
  MediaFileId integer [not null]
  Type stream_type [not null]
  Index integer [not null, note: 'Position of the stream inside the file']
  Codec text
  Language text
  Channels integer
  Width integer
  Height integer
  IsDefaultTrack boolean [not null]
  SubtitleType subtitle_type [null, note: 'Only for subtitle streams']
  Note: 'One video, audio, or subtitle stream inside a file.'
}

//////////////////////////////////////////////////////////////
// Movies
//////////////////////////////////////////////////////////////

Table Movies [headercolor: #2EA043] {
  Id integer [pk, increment]
  LibraryId integer [not null]
  TmdbId integer
  ImdbId varchar(16)
  Title varchar(255) [not null]
  SortTitle varchar(255) [not null]
  Year integer
  RuntimeSeconds integer
  Overview text
  PosterImageKey text [note: 'Key into the image cache folder, not a URL']
  MetadataStatus metadata_status [not null]
  IsMetadataLocked boolean [not null]
  AddedAt datetime [not null, default: `CURRENT_TIMESTAMP`]

  indexes {
    TmdbId
    ImdbId
  }
}

//////////////////////////////////////////////////////////////
// TV
//////////////////////////////////////////////////////////////

Table TvShows [headercolor: #2EA043] {
  Id integer [pk, increment]
  LibraryId integer [not null]
  TmdbId integer
  ImdbId varchar(16)
  Title varchar(255) [not null]
  SortTitle varchar(255) [not null]
  Year integer
  Overview text
  PosterImageKey text
  MetadataStatus metadata_status [not null]
  IsMetadataLocked boolean [not null]

  indexes {
    TmdbId
    ImdbId
  }
}

Table Seasons [headercolor: #2EA043] {
  Id integer [pk, increment]
  TvShowId integer [not null]
  SeasonNumber integer [not null]
  Overview text
  PosterImageKey text
  IsMetadataLocked boolean [not null]

  indexes {
    (TvShowId, SeasonNumber) [unique, note: 'One season 2 per show']
  }
}

Table Episodes [headercolor: #2EA043] {
  Id integer [pk, increment]
  SeasonId integer [not null]
  EpisodeNumber integer [not null]
  Title varchar(255) [not null]
  RuntimeSeconds integer
  Overview text
  IsMetadataLocked boolean [not null]

  indexes {
    (SeasonId, EpisodeNumber) [unique, note: 'One episode 5 per season']
  }
}

//////////////////////////////////////////////////////////////
// Music
//////////////////////////////////////////////////////////////

Table Artists [headercolor: #2EA043] {
  Id integer [pk, increment]
  LibraryId integer [not null]
  MusicBrainzId varchar(36)
  Name varchar(255) [not null]
  SortName varchar(255) [not null]
  Bio text
  ImageKey text
  IsMetadataLocked boolean [not null]

  indexes {
    MusicBrainzId
  }
}

Table Albums [headercolor: #2EA043] {
  Id integer [pk, increment]
  ArtistId integer [not null, note: 'The album artist. Albums reach their library through it.']
  MusicBrainzId varchar(36)
  Title varchar(255) [not null]
  SortTitle varchar(255) [not null]
  Year integer
  CoverImageKey text
  MetadataStatus metadata_status [not null]
  IsMetadataLocked boolean [not null]

  indexes {
    (ArtistId, Title) [note: 'Not unique: an artist can have two albums with one name']
    MusicBrainzId
  }
}

Table Tracks [headercolor: #2EA043] {
  Id integer [pk, increment]
  AlbumId integer [not null]
  DiscNumber integer [not null, note: '1 unless the album has several discs']
  TrackNumber integer [not null, note: 'Phase 2B Step 4 makes this optional']
  MusicBrainzId varchar(36)
  Title varchar(255) [not null]
  DurationSeconds integer
  ArtistCredit varchar(255) [note: 'Display text, such as "A feat. B"']
  IsMetadataLocked boolean [not null]

  indexes {
    (AlbumId, DiscNumber, TrackNumber) [unique, note: 'The same track cannot be added twice']
    MusicBrainzId
  }
}

//////////////////////////////////////////////////////////////
// Genres (shared by every library)
//////////////////////////////////////////////////////////////

Table Genres [headercolor: #8250DF] {
  Id integer [pk, increment]
  Name varchar(100) [not null, unique]
  Note: '''
  Shared by every library. A genre nothing links to any more is deleted by
  a clean-up after each scan and each library delete (Phase 2B Step 6).
  A database cascade can't do this: Genres is the parent, so nothing
  points at it from above.
  '''
}

Table GenreMovie [headercolor: #8250DF] {
  GenresId integer [not null]
  MovieId integer [not null]
  indexes {
    (GenresId, MovieId) [pk]
  }
}

Table GenreTvShow [headercolor: #8250DF] {
  GenresId integer [not null]
  TvShowId integer [not null]
  indexes {
    (GenresId, TvShowId) [pk]
  }
}

Table ArtistGenre [headercolor: #8250DF] {
  ArtistId integer [not null]
  GenresId integer [not null]
  indexes {
    (ArtistId, GenresId) [pk]
  }
}

Table AlbumGenre [headercolor: #8250DF] {
  AlbumId integer [not null]
  GenresId integer [not null]
  indexes {
    (AlbumId, GenresId) [pk]
  }
}

Table ArtistTrack [headercolor: #8250DF] {
  ArtistsId integer [not null]
  TrackId integer [not null]
  indexes {
    (ArtistsId, TrackId) [pk]
  }
  Note: 'Extra artists on one track. Empty when the track is by the album artist alone.'
}

//////////////////////////////////////////////////////////////
// Members
//////////////////////////////////////////////////////////////

Table Members [headercolor: #D29922] {
  Id integer [pk, increment]
  FirebaseUid varchar(128) [not null, unique]
  DisplayName varchar(255) [not null, note: 'Cached from users/{uid}, refreshed on every member sync']
  Avatar text [note: 'Cached from users/{uid}, refreshed on every member sync']
  Role member_role [not null]
  Status member_status [not null, note: 'Removed members keep their row, so history survives a re-invite, unless the owner forgets them']
  LastSeenAt datetime
  MaxStreamingBitrateKbps integer [null, note: 'null = no limit']
  DownloadsAllowed boolean [not null]
  Note: '''
  The Server's synced copy of the group, plus what each member may do here.
  The Hub is the source of truth for who is in the group; this table is the
  source of truth for permissions. No email or password is stored.
  A row is deleted only when the owner chooses "forget" for a Removed
  member (Phase 6 Step 2). That deletes their progress and permissions.
  '''
}

Table LibraryMember [headercolor: #D29922] {
  AllowedLibrariesId integer [not null]
  MembersId integer [not null]
  indexes {
    (AllowedLibrariesId, MembersId) [pk]
  }
  Note: 'Which libraries each member may see.'
}

Table PlaybackStates [headercolor: #D29922] {
  Id integer [pk, increment]
  MemberId integer [not null]
  MovieId integer [null]
  EpisodeId integer [null]
  TrackId integer [null]
  PositionSeconds integer [not null]
  Completed boolean [not null]
  PlayCount integer [not null]
  LastPlayedAt datetime [not null]

  indexes {
    (MemberId, MovieId) [unique]
    (MemberId, EpisodeId) [unique]
    (MemberId, TrackId) [unique]
    (MemberId, LastPlayedAt)
  }
  Note: '''
  One member's progress through one work.
  CHECK CK_PlaybackStates_ExactlyOneWork: exactly one of MovieId, EpisodeId,
  TrackId is set. The unique indexes still work with the empty ones,
  because SQLite never treats two NULLs as equal.
  '''
}

//////////////////////////////////////////////////////////////
// PLANNED - not in the code yet
//////////////////////////////////////////////////////////////

Table Settings [headercolor: #6E7781] {
  Name text [pk]
  Value text [not null]
  Note: '''
  PLANNED, Phase 2A Step 10. First holds the saved membershipVersion
  (Flow D). Later also: the TMDB key the owner types in (Phase 2B Step 8)
  and the server's default theme (Phase 6 Step 10).
  '''
}

Table Collections [headercolor: #6E7781] {
  Id integer [pk, increment]
  Name varchar(255) [not null]
  Description text
  CreatedAt datetime [not null]
  Note: 'PLANNED, Phase 5 Step 3B (stretch). Owner-made groups across libraries.'
}

Table CollectionItems [headercolor: #6E7781] {
  Id integer [pk, increment]
  CollectionId integer [not null]
  MovieId integer [null]
  TvShowId integer [null]
  AlbumId integer [null]
  Position integer [not null]
  Note: 'PLANNED. Exactly one of MovieId, TvShowId, AlbumId (same pattern as PlaybackStates).'
}

Table Comments [headercolor: #6E7781] {
  Id integer [pk, increment]
  MemberId integer [null, note: 'Emptied when the author is removed: shown as "Former member"']
  MovieId integer [null]
  EpisodeId integer [null]
  TrackId integer [null]
  Text text [not null]
  PositionSeconds integer [null, note: 'Optional moment in the item, e.g. 12:34']
  CreatedAt datetime [not null]
  EditedAt datetime
  Note: 'PLANNED, Phase 6. Exactly one linked work (same pattern as PlaybackStates).'
}

Table Conversations [headercolor: #6E7781] {
  Id integer [pk, increment]
  Type text [not null, note: 'group or direct']
  MemberAId integer [null, note: 'Direct only: lower member ID. Emptied if that member is forgotten.']
  MemberBId integer [null, note: 'Direct only: higher member ID. Emptied if that member is forgotten.']
  CreatedAt datetime [not null]
  LastMessageAt datetime [note: 'For "my conversations by last activity"']

  indexes {
    (MemberAId, MemberBId) [unique, note: 'One DM per pair on this server']
  }
  Note: 'PLANNED, Phase 6 Step 4. Exactly one group conversation per server.'
}

Table Messages [headercolor: #6E7781] {
  Id integer [pk, increment]
  ConversationId integer [not null]
  SenderMemberId integer [null, note: 'Emptied when the sender is removed: shown as "Former member"']
  ClientMessageId text [not null, note: 'Picked by the browser so a retried send is not saved twice']
  Text text [not null]
  CreatedAt datetime [not null, note: 'Set by the Server, never the browser']
  EditedAt datetime
  IsDeleted boolean [not null]
  ReplyToMessageId integer [null]
  SharedMovieId integer [null]
  SharedEpisodeId integer [null]
  SharedTrackId integer [null]
  Encryption text [not null, default: 'none']

  indexes {
    (ConversationId, CreatedAt) [note: 'Messages in a conversation by time']
    (SenderMemberId, ClientMessageId) [unique]
  }
  Note: '''
  PLANNED, Phase 6 Step 4.
  CHECK: at most one of SharedMovieId, SharedEpisodeId, SharedTrackId is set
  (same pattern as MediaFiles). If the shared item is deleted, the link is
  emptied and the message shows "no longer available".
  '''
}

Table ConversationStates [headercolor: #6E7781] {
  MemberId integer [not null]
  ConversationId integer [not null]
  LastReadAt datetime
  IsMuted boolean [not null]
  indexes {
    (MemberId, ConversationId) [pk]
  }
  Note: 'PLANNED, Phase 6 Step 4.'
}

Table Blocks [headercolor: #6E7781] {
  BlockerMemberId integer [not null]
  BlockedMemberId integer [not null]
  CreatedAt datetime [not null]
  indexes {
    (BlockerMemberId, BlockedMemberId) [pk]
  }
  Note: 'PLANNED, Phase 6 Step 4.'
}

Table MessageReports [headercolor: #6E7781] {
  Id integer [pk, increment]
  MessageId integer [not null]
  ReporterMemberId integer [null, note: 'Emptied if the reporter is forgotten; the report stays for the owner']
  Reason text
  CreatedAt datetime [not null]
  Status text [not null, note: 'open or closed']
  Note: 'PLANNED, Phase 6 Step 7. Seen by the owner, never by the Hub.'
}

//////////////////////////////////////////////////////////////
// Relationships
//////////////////////////////////////////////////////////////

// Libraries and files
Ref: LibraryPaths.LibraryId > Libraries.Id [delete: cascade]
Ref: MediaFiles.LibraryPathId > LibraryPaths.Id [delete: cascade]
Ref: MediaStreams.MediaFileId > MediaFiles.Id [delete: cascade]

// A file outlives the work it was matched to: it waits to be matched again
Ref: MediaFiles.MovieId > Movies.Id [delete: set null]
Ref: MediaFiles.EpisodeId > Episodes.Id [delete: set null]
Ref: MediaFiles.TrackId > Tracks.Id [delete: set null]

// Works belong to a library
Ref: Movies.LibraryId > Libraries.Id [delete: cascade]
Ref: TvShows.LibraryId > Libraries.Id [delete: cascade]
Ref: Artists.LibraryId > Libraries.Id [delete: cascade]

// TV and music hierarchies
Ref: Seasons.TvShowId > TvShows.Id [delete: cascade]
Ref: Episodes.SeasonId > Seasons.Id [delete: cascade]
Ref: Albums.ArtistId > Artists.Id [delete: cascade]
Ref: Tracks.AlbumId > Albums.Id [delete: cascade]

// Genre and artist join tables
Ref: GenreMovie.GenresId > Genres.Id [delete: cascade]
Ref: GenreMovie.MovieId > Movies.Id [delete: cascade]
Ref: GenreTvShow.GenresId > Genres.Id [delete: cascade]
Ref: GenreTvShow.TvShowId > TvShows.Id [delete: cascade]
Ref: ArtistGenre.GenresId > Genres.Id [delete: cascade]
Ref: ArtistGenre.ArtistId > Artists.Id [delete: cascade]
Ref: AlbumGenre.GenresId > Genres.Id [delete: cascade]
Ref: AlbumGenre.AlbumId > Albums.Id [delete: cascade]
Ref: ArtistTrack.ArtistsId > Artists.Id [delete: cascade]
Ref: ArtistTrack.TrackId > Tracks.Id [delete: cascade]

// Members
Ref: LibraryMember.AllowedLibrariesId > Libraries.Id [delete: cascade]
Ref: LibraryMember.MembersId > Members.Id [delete: cascade]
Ref: PlaybackStates.MemberId > Members.Id [delete: cascade]
Ref: PlaybackStates.MovieId > Movies.Id [delete: cascade]
Ref: PlaybackStates.EpisodeId > Episodes.Id [delete: cascade]
Ref: PlaybackStates.TrackId > Tracks.Id [delete: cascade]

//////////////////////////////////////////////////////////////
// Relationships (planned)
//////////////////////////////////////////////////////////////

Ref: CollectionItems.CollectionId > Collections.Id [delete: cascade]
Ref: CollectionItems.MovieId > Movies.Id [delete: cascade]
Ref: CollectionItems.TvShowId > TvShows.Id [delete: cascade]
Ref: CollectionItems.AlbumId > Albums.Id [delete: cascade]

// Members are only deleted by the owner's "forget" action (Phase 6 Step 2).
// What others can still see (comments, messages, reports) is unlinked, not deleted.
Ref: Comments.MemberId > Members.Id [delete: set null]
Ref: Comments.MovieId > Movies.Id [delete: cascade]
Ref: Comments.EpisodeId > Episodes.Id [delete: cascade]
Ref: Comments.TrackId > Tracks.Id [delete: cascade]

Ref: Conversations.MemberAId > Members.Id [delete: set null]
Ref: Conversations.MemberBId > Members.Id [delete: set null]
Ref: Messages.ConversationId > Conversations.Id [delete: cascade]
Ref: Messages.SenderMemberId > Members.Id [delete: set null]
Ref: Messages.ReplyToMessageId > Messages.Id [delete: set null]
Ref: Messages.SharedMovieId > Movies.Id [delete: set null]
Ref: Messages.SharedEpisodeId > Episodes.Id [delete: set null]
Ref: Messages.SharedTrackId > Tracks.Id [delete: set null]
Ref: ConversationStates.MemberId > Members.Id [delete: cascade]
Ref: ConversationStates.ConversationId > Conversations.Id [delete: cascade]
Ref: Blocks.BlockerMemberId > Members.Id [delete: cascade]
Ref: Blocks.BlockedMemberId > Members.Id [delete: cascade]
Ref: MessageReports.MessageId > Messages.Id [delete: cascade]
Ref: MessageReports.ReporterMemberId > Members.Id [delete: set null]

//////////////////////////////////////////////////////////////
// Groups
//////////////////////////////////////////////////////////////

TableGroup library_and_files [color: #1168BD] {
  Libraries
  LibraryPaths
  MediaFiles
  MediaStreams
}

TableGroup works [color: #2EA043] {
  Movies
  TvShows
  Seasons
  Episodes
  Artists
  Albums
  Tracks
}

TableGroup genres_and_credits [color: #8250DF] {
  Genres
  GenreMovie
  GenreTvShow
  ArtistGenre
  AlbumGenre
  ArtistTrack
}

TableGroup members [color: #D29922] {
  Members
  LibraryMember
  PlaybackStates
}

TableGroup planned [color: #6E7781] {
  Settings
  Collections
  CollectionItems
  Comments
  Conversations
  Messages
  ConversationStates
  Blocks
  MessageReports
}
```

### Relationships

| One X                 | has many Y            | Can Y exist alone? | Deleting X does this to Y            | Where it's set                   |
| --------------------- | --------------------- | ------------------ | ------------------------------------ | -------------------------------- |
| Library               | LibraryPath           | No                 | Deletes it                           | LibraryPathConfiguration         |
| LibraryPath           | MediaFile             | No                 | Deletes it                           | MediaFileConfiguration           |
| MediaFile             | MediaStream           | No                 | Deletes it                           | MediaStreamConfiguration         |
| Library               | Movie, TvShow, Artist | No                 | Deletes it                           | Movie/TVShow/ArtistConfiguration |
| TvShow                | Season                | No                 | Deletes it                           | SeasonConfiguration              |
| Season                | Episode               | No                 | Deletes it                           | EpisodeConfiguration             |
| Artist                | Album                 | No                 | Deletes it                           | AlbumConfiguration               |
| Album                 | Track                 | No                 | Deletes it                           | TrackConfiguration               |
| Movie, Episode, Track | MediaFile (0 or more) | **Yes**            | **Empties the link**, keeps the file | MediaFileConfiguration           |
| Member                | PlaybackState         | No                 | Deletes it                           | PlaybackStateConfiguration       |
| Movie, Episode, Track | PlaybackState         | No                 | Deletes it                           | PlaybackStateConfiguration       |

| Many X                       | to many Y              | Through                                          | Deleting either side                                         |
| ---------------------------- | ---------------------- | ------------------------------------------------ | ------------------------------------------------------------ |
| Member                       | Library                | LibraryMember                                    | Removes the link only. Deleting a library keeps its members. |
| Movie, TvShow, Artist, Album | Genre                  | GenreMovie, GenreTvShow, ArtistGenre, AlbumGenre | Removes the link only. Unused genres are cleaned up after.   |
| Track                        | Artist (extra credits) | ArtistTrack                                      | Removes the link only.                                       |

**One delete, followed all the way down.** Deleting a library removes its folders, which removes their files and streams. It also removes its movies, shows (with seasons and episodes) and artists (with albums and tracks), and with them every member's progress on those works. Members stay, minus their access to that library.

### Unique rules that matter

| Rule                                                              | Stops                                                                   |
| ----------------------------------------------------------------- | ----------------------------------------------------------------------- |
| `LibraryPaths.Path` unique                                        | One folder being scanned into two libraries                             |
| `MediaFiles.FilePath` unique                                      | The scanner adding the same file twice                                  |
| `Members.FirebaseUid` unique                                      | Two local rows for one person (the sync would not know which to update) |
| `Genres.Name` unique, ignoring case                               | "Rock" and "rock" as two genres                                         |
| `(TvShowId, SeasonNumber)` and `(SeasonId, EpisodeNumber)` unique | Two "Season 2"s, or two "Episode 5"s                                    |
| `(AlbumId, DiscNumber, TrackNumber)` unique                       | The same track added twice                                              |
| `(MemberId, MovieId / EpisodeId / TrackId)` unique                | Two progress rows for one member and one work                           |
| CHECK: MediaFile has **at most one** work                         | A file being both a movie and an episode                                |
| CHECK: PlaybackState has **exactly one** work                     | Progress on nothing, or on two things at once                           |

EF Core also adds an ordinary index to every foreign key column. They aren't listed in the DBML to keep it readable.

---

## Part (b) - Hub Database (Cloud Firestore)

### Start from the questions

Firestore can't join, so every screen should be one query or one document read. These are the reads Shogun Web and Hub Functions make, and the path that answers each.

| #   | Question                                   | Asked by                            | Answered by                                                                       | Index needed?                                                                |
| --- | ------------------------------------------ | ----------------------------------- | --------------------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| Q1  | My profile                                 | Shogun Web (Flow B)                 | Read `users/{uid}`                                                                | No, direct read                                                              |
| Q2  | All servers I'm in, kept live              | Shogun Web (Flow C)                 | `servers` where `memberUids` array-contains my uid                                | No: Firestore indexes arrays automatically. **Yes** if you also sort by name |
| Q3  | The members of server X, with their names  | Shogun Web, Hub Functions           | `servers/{serverId}/members`, then `users/{uid}` for each (at most 5 reads)       | No                                                                           |
| Q4  | Is this caller a member of server X?       | Security Rules, getServerPass       | `memberUids` on `servers/{serverId}`, no extra read                               | No                                                                           |
| Q5  | Is this server credential right?           | Hub Functions (heartbeat)           | Read `serverSecrets/{serverId}`                                                   | No, direct read                                                              |
| Q6  | Which claim does this code belong to?      | claimServer                         | `serverClaims` where `claimCodeHash` == hash(code)                                | No                                                                           |
| Q7  | Has my claim been claimed?                 | getClaimStatus                      | `serverClaims` where `serverId` == X and `registrationSecretHash` == hash(secret) | No: equality-only filters merge single-field indexes                         |
| Q8  | Has this address or user called too often? | Hub Functions                       | Read `rateLimits/{key}`                                                           | No, direct read                                                              |
| Q9  | Which servers stopped sending heartbeats?  | Scheduled function (every 5 min)    | `servers` where `status` == "online" and `lastHeartbeatAt` < now - 6 min          | **Yes**, composite (`status`, `lastHeartbeatAt`)                             |
| Q10 | Pending invites for server X               | listInvites, acceptInvite (Phase 6) | `invites` where `serverId` == X and `status` == "pending"                         | No                                                                           |
| Q11 | Which invite is this link for?             | previewInvite, acceptInvite         | `invites` where `tokenHash` == hash(token)                                        | No                                                                           |
| Q12 | Push tokens for user U                     | notifyMembers (Phase 6)             | `users/{uid}/devices`                                                             | No                                                                           |
| Q13 | Published themes, newest first             | Shogun Web (Phase 6)                | `themes` where `status` == "published", ordered by `createdAt`                    | **Yes**, composite                                                           |
| Q14 | Theme by share code                        | Shogun Web                          | `themes` where `shareCode` == C                                                   | No                                                                           |
| Q15 | Open reports                               | Admin page (Phase 6)                | `reports` where `status` == "open", ordered by `createdAt`                        | **Yes**, composite                                                           |

### The tree

```text
users/{uid}                              public profile only
│   └── devices/{deviceId}               push tokens                (planned, Phase 6)
servers/{serverId}                       one per claimed server
│   └── members/{uid}                    one per person in the group
serverSecrets/{serverId}                 credential hash            no app access
serverClaims/{claimId}                   claims in progress         no app access
rateLimits/{key}                         abuse counters             no app access
invites/{inviteId}                       group invites              (planned, Phase 6)
themes/{themeId}                         Workshop themes            (planned, Phase 6)
reports/{reportId}                       reports to the admin       (planned, Phase 6)
moderationLog/{entryId}                  admin actions, append-only (planned, Phase 6)
deviceCodes/{codeId}                     TV sign-in codes           (planned, Phase 8)
```

`serverSecrets` is its own top-level collection instead of a field on `servers/{serverId}`, because Security Rules allow or deny **whole documents**. A member can read their server's document, so anything kept on it would be readable too.

### Diagram (DBML)

dbdiagram.io draws relational tables, so this diagram bends DBML a little:

- Each **table is a collection**. Its full path is in the table note.
- A field marked **(from path)** isn't stored in the document. It's the parent document's ID, taken from the path. It's drawn as a field so the parent link shows up as a line.
- **Lines are not enforced.** Firestore has no foreign keys and no cascades. A line only means "this field holds that document's ID". Keeping them in step is Hub Functions' job.
- Types are Firestore's own: `string`, `number`, `boolean`, `timestamp`, `array`, `map`.

```dbml
Project shogun_hub {
  database_type: 'Cloud Firestore'
  Note: '''
  The Shogun Hub's Firestore database, drawn as tables so dbdiagram.io can
  show it. Each table is a collection. Lines show which field holds another
  document's ID; Firestore does not enforce them. Grey tables are planned
  for later phases.
  '''
}

//////////////////////////////////////////////////////////////
// Accounts
//////////////////////////////////////////////////////////////

Table users [headercolor: #1168BD] {
  uid string [pk, note: 'Document ID = the Firebase Auth UID']
  displayName string
  avatarPath string [note: 'Path in Cloud Storage']
  createdAt timestamp
  Note: '''
  Path: users/{uid}
  Public profile only. No email or private data: Firebase Auth holds that.
  Written by: the user themselves (their own document only).
  '''
}

Table user_devices [headercolor: #6E7781] {
  uid string [note: '(from path)']
  deviceId string [pk]
  fcmToken string
  platform string [note: 'web, android, ios']
  createdAt timestamp
  lastUsedAt timestamp
  Note: '''
  Path: users/{uid}/devices/{deviceId}
  PLANNED, Phase 6 Step 6. One FCM push token per browser or device.
  Removed on sign-out, and when FCM reports it invalid.
  '''
}

//////////////////////////////////////////////////////////////
// Servers and groups
//////////////////////////////////////////////////////////////

Table servers [headercolor: #2EA043] {
  serverId string [pk, note: 'The ID the Server made on first start (its server-id file)']
  name string [note: 'Sent with every heartbeat, so a rename reaches the Hub within about 2 minutes']
  ownerUid string
  memberUids array [note: 'UIDs, owner included, at most 5. Answers Q2 and Q4.']
  membershipVersion number [note: 'Raised by every membership change. Returned by heartbeats.']
  status string [note: 'online, scanning, busy, warning, offline']
  lastHeartbeatAt timestamp [note: "Hub Functions' clock, never the Server's"]
  addresses array [note: 'HTTPS addresses the Server reports']
  version string
  needsRepairing boolean [note: 'Set when the owner revokes the credential (Phase 2A Step 7B)']
  Note: '''
  Path: servers/{serverId}
  Read by: its members (Security Rules check memberUids).
  Written by: Hub Functions only.
  '''
}

Table server_members [headercolor: #2EA043] {
  serverId string [note: '(from path)']
  uid string [pk, note: 'Document ID = the member UID']
  role string [note: 'owner or member']
  joinedAt timestamp
  Note: '''
  Path: servers/{serverId}/members/{uid}
  The source of truth for who is in a group. The Server's Members table is
  a synced copy. Read by: the server's members. Written by: Hub Functions.
  No names here: names are read from users/{uid}, so they never go stale.
  '''
}

Table serverSecrets [headercolor: #CF222E] {
  serverId string [pk]
  credentialHash string
  previousCredentialHash string [null, note: 'Only during a rotation grace period']
  rotatedAt timestamp
  Note: '''
  Path: serverSecrets/{serverId}
  NO APP MAY READ OR WRITE THIS. Hub Functions only (Admin SDK).
  '''
}

Table serverClaims [headercolor: #CF222E] {
  claimId string [pk]
  serverId string
  serverName string
  claimCodeHash string [note: 'Answers Q6']
  registrationSecretHash string [note: 'With serverId, answers Q7']
  status string [note: 'pending or claimed']
  expiresAt timestamp [note: '30 minutes after creation. TTL policy deletes old claims.']
  ownerUid string [null, note: 'Set when claimed']
  pendingCredential string [null, note: 'RAW credential, for seconds, until the Server collects it']
  Note: '''
  Path: serverClaims/{claimId}
  NO APP MAY READ OR WRITE THIS. Deleted when the Server collects its credential.
  '''
}

Table rateLimits [headercolor: #CF222E] {
  key string [pk, note: 'Function name + hashed caller (IP or UID) + time window']
  count number
  windowStart timestamp
  expiresAt timestamp [note: 'TTL policy deletes old counters']
  Note: '''
  Path: rateLimits/{key}
  Phase 2A Step 5. Simple counters, Hub Functions only.
  '''
}

//////////////////////////////////////////////////////////////
// PLANNED
//////////////////////////////////////////////////////////////

Table invites [headercolor: #6E7781] {
  inviteId string [pk]
  serverId string
  invitedByUid string
  tokenHash string [note: 'The raw token is only in the invite link']
  name string [null, note: 'Optional, e.g. "Mum"']
  status string [note: 'pending, accepted, revoked, expired']
  createdAt timestamp
  expiresAt timestamp [note: 'Default 7 days. TTL policy cleans up.']
  Note: '''
  Path: invites/{inviteId}
  PLANNED, Phase 6 Step 1. Hub Functions only. Pending invites count toward
  the 4-member limit.
  '''
}

Table themes [headercolor: #6E7781] {
  themeId string [pk]
  authorUid string
  name string
  data map [note: 'Theme tokens only: no CSS, code, fonts, or URLs']
  shareCode string
  status string [note: 'published or removed']
  createdAt timestamp
  Note: '''
  Path: themes/{themeId}
  PLANNED, Phase 6. Written by publishTheme; read by everyone signed in.
  '''
}

Table reports [headercolor: #6E7781] {
  reportId string [pk]
  reporterUid string
  targetType string [note: 'theme or account']
  targetId string [note: 'A themeId or a uid']
  reason string
  pastedText string [null, note: 'Only if the reporter chooses to paste it']
  status string [note: 'open or closed']
  createdAt timestamp
  Note: '''
  Path: reports/{reportId}
  PLANNED, Phase 6 Step 7. Hub Functions write; only the admin reads.
  '''
}

Table moderationLog [headercolor: #6E7781] {
  entryId string [pk]
  adminUid string
  action string [note: 'removeTheme, disableAccount, closeReport, ...']
  targetType string
  targetId string
  reason string [note: 'The admin must type one']
  at timestamp [note: 'Server time']
  Note: '''
  Path: moderationLog/{entryId}
  PLANNED, Phase 6 Step 7. APPEND-ONLY: no app reads or writes, and no
  function updates or deletes an entry. A TTL policy may expire old ones.
  '''
}

Table deviceCodes [headercolor: #6E7781] {
  codeId string [pk]
  deviceCodeHash string
  userCode string [note: 'Short, no 0/O or 1/I']
  status string [note: 'pending, approved, expired']
  approvedByUid string [null]
  expiresAt timestamp [note: 'About 10 minutes. TTL policy.']
  Note: '''
  Path: deviceCodes/{codeId}
  PLANNED, Phase 8. TV sign-in. Hub Functions only.
  '''
}

//////////////////////////////////////////////////////////////
// "Holds the ID of" lines (not enforced by Firestore)
//////////////////////////////////////////////////////////////

// Parent and subcollection
Ref: user_devices.uid > users.uid
Ref: server_members.serverId > servers.serverId

// Field holds another document's ID
Ref: server_members.uid > users.uid
Ref: servers.ownerUid > users.uid
Ref: servers.memberUids <> users.uid
Ref: serverSecrets.serverId - servers.serverId
Ref: serverClaims.serverId > servers.serverId
Ref: serverClaims.ownerUid > users.uid
Ref: invites.serverId > servers.serverId
Ref: invites.invitedByUid > users.uid
Ref: themes.authorUid > users.uid
Ref: reports.reporterUid > users.uid
Ref: moderationLog.adminUid > users.uid
Ref: deviceCodes.approvedByUid > users.uid

TableGroup accounts [color: #1168BD] {
  users
  user_devices
}

TableGroup servers_and_groups [color: #2EA043] {
  servers
  server_members
  invites
}

TableGroup functions_only [color: #CF222E] {
  serverSecrets
  serverClaims
  rateLimits
  moderationLog
  deviceCodes
  reports
}

TableGroup workshop [color: #6E7781] {
  themes
}
```

### Who reads and writes each collection

**Hub Functions** use the Admin SDK, which skips Security Rules, so "Hub Functions" in the _writes_ column means _no app may write it_.

| Path                               | Fields                                                                                                      | Who reads it                                                    | Who writes it                                                                     | Why it's shaped this way                                                                                                                  |
| ---------------------------------- | ----------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------- | --------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| `users/{uid}`                      | displayName, avatarPath, createdAt                                                                          | Any signed-in user                                              | **The user, their own document only**                                             | Document ID = UID, so Rules can say "only you write your own". No email, because other members can read it.                               |
| `users/{uid}/devices/{deviceId}`   | fcmToken, platform, createdAt, lastUsedAt                                                                   | The user                                                        | The user (add on opt-in, remove on sign-out); Hub Functions delete invalid tokens | A subcollection, so tokens stay private while the profile above stays readable.                                                           |
| `servers/{serverId}`               | name, ownerUid, memberUids, membershipVersion, status, lastHeartbeatAt, addresses, version, needsRepairing  | Its members                                                     | Hub Functions                                                                     | `memberUids` makes "my servers" one query (Q2) and lets Rules check membership without a second read (Q4). Capped at 5, so it stays tiny. |
| `servers/{serverId}/members/{uid}` | role, joinedAt                                                                                              | Members of that server                                          | Hub Functions                                                                     | Details too big for an array. Downloaded by the Server when `membershipVersion` changes. No copied names, so none can go stale.           |
| `serverSecrets/{serverId}`         | credentialHash, previousCredentialHash, rotatedAt                                                           | **No app, ever**                                                | Hub Functions                                                                     | Split from `servers` because Rules can't hide one field of a readable document.                                                           |
| `serverClaims/{claimId}`           | serverId, serverName, claimCodeHash, registrationSecretHash, status, expiresAt, ownerUid, pendingCredential | **No app, ever**                                                | Hub Functions                                                                     | Short-lived. Holds the raw credential for seconds (Flow A). TTL deletes leftovers.                                                        |
| `rateLimits/{key}`                 | count, windowStart, expiresAt                                                                               | **No app, ever**                                                | Hub Functions                                                                     | One direct read per call (Q8). Caller hashed, so no raw IPs are kept.                                                                     |
| `invites/{inviteId}`               | serverId, invitedByUid, tokenHash, name, status, createdAt, expiresAt                                       | **No app** (previewInvite and listInvites return what's needed) | Hub Functions                                                                     | Reading invites directly would leak who's being invited. Acceptance runs in a transaction to enforce the limit.                           |
| `themes/{themeId}`                 | authorUid, name, data, shareCode, status, createdAt                                                         | Any signed-in user                                              | Hub Functions (publishTheme)                                                      | Validated by a function, so no CSS or URLs slip in.                                                                                       |
| `reports/{reportId}`               | reporterUid, targetType, targetId, reason, pastedText, status, createdAt                                    | The admin only (custom claim)                                   | Hub Functions                                                                     |                                                                                                                                           |
| `moderationLog/{entryId}`          | adminUid, action, targetType, targetId, reason, at                                                          | **No app, ever**                                                | Hub Functions, append-only                                                        | Outlives function logs (30 days) for later disputes.                                                                                      |
| `deviceCodes/{codeId}`             | deviceCodeHash, userCode, status, approvedByUid, expiresAt                                                  | **No app**                                                      | Hub Functions                                                                     | Short-lived; TTL policy.                                                                                                                  |

### Indexes to add

Firestore indexes every single field by itself, including array fields. Only these need a **composite** index in the indexes file:

| Query                                       | Composite index                                    |
| ------------------------------------------- | -------------------------------------------------- |
| Q9: servers that stopped sending heartbeats | `servers`: `status` ASC, `lastHeartbeatAt` ASC     |
| Q2, if the server list is sorted by name    | `servers`: `memberUids` ARRAY_CONTAINS, `name` ASC |
| Q13: published themes, newest first         | `themes`: `status` ASC, `createdAt` DESC           |
| Q15: open reports, oldest first             | `reports`: `status` ASC, `createdAt` ASC           |

TTL policies (automatic deletion by a timestamp field): `serverClaims.expiresAt`, `rateLimits.expiresAt`, `invites.expiresAt`, `deviceCodes.expiresAt`, and `moderationLog` once its retention is decided.

---

## How the two models meet

| Data                                      | Hub (Firestore)                                   | Server (SQLite)                                              | Which is the source of truth?                                                               |
| ----------------------------------------- | ------------------------------------------------- | ------------------------------------------------------------ | ------------------------------------------------------------------------------------------- |
| Who is in the group                       | `servers/{id}.memberUids`, `servers/{id}/members` | `Members` (Status Active / Removed)                          | **Hub.** The Server catches up when a heartbeat returns a new `membershipVersion` (Flow D). |
| Profile (name, avatar)                    | `users/{uid}`                                     | `Members.DisplayName`, `Members.Avatar`                      | **Hub.** The Server's copy is refreshed on every member sync, and a profile change raises `membershipVersion` on each of that user's servers, so a rename reaches every Server within about 2 minutes. |
| Per-member permissions                    | —                                                 | `Members` (bitrate, downloads), `LibraryMember`              | **Server.** The Hub never sees them.                                                        |
| Server credential                         | `serverSecrets` (hash)                            | Raw, in a file in the data folder                            | Both: the Server holds the secret, the Hub holds proof of it.                               |
| Server ID                                 | Document ID of `servers/{serverId}`               | `server-id` file in the data folder                          | **Server.** Made on first start, never changed.                                             |
| Membership version                        | `servers/{id}.membershipVersion`                  | `Settings` (added in Phase 2A Step 10)                       | **Hub.** The Server's copy only says "how far I've caught up".                              |
| Watch progress, comments, chat, libraries | **Never**                                         | `PlaybackStates`, `Comments`, `Messages`, the library tables | **Server only.** Privacy NFR in the requirements.                                           |

Every row of [architecture.md §7](../roadmap/architecture.md#7-where-each-piece-of-data-lives) is covered: password hashes and sessions live in Firebase Auth (not drawn), the pass signing key lives in Secret Manager (not drawn), and theme images live in Cloud Storage (not drawn, `avatarPath` and theme image paths point there).

---

## Decisions

These came up while drawing both models. Each one is now settled, and the roadmap step it changed is linked.

| # | Question | Decision | Roadmap change |
|---|----------|----------|----------------|
| 1 | Where does the Server save `membershipVersion`? | In the `Settings` table, which moves forward from Phase 2B to Phase 2A. | [Phase 2A Step 10](../roadmap/phase-2a-firebase-hub.md#step-10--the-server-trusts-passes-and-syncs-members) creates it; [Phase 2B](../roadmap/phase-2b-library-and-metadata.md#schema-additions-for-this-phase) reuses it for the TMDB key. |
| 2 | Phase 2A listed `conversations` as a Firestore collection, but Phase 6 puts chat in SQLite. | Chat lives in SQLite only. The Hub never stores it. | Removed from the planned list in [Phase 2A Step 3](../roadmap/phase-2a-firebase-hub.md#step-3--design-the-firestore-data-model). |
| 3 | Should a re-invited member get their old progress back? | Yes, by default: Removed members keep their row. The owner can also **forget** a Removed member, which deletes their progress and permissions. Comments, messages, and reports they left are already anonymized, and stay. | [Phase 6 Step 2](../roadmap/phase-6-social-and-customization.md#step-2--managing-members-and-permissions) adds the forget action. Chat and comment links to members are now `set null` (see the DBML). |
| 4 | Unused genres pile up. | Delete them. A database cascade can't (Genres is the parent), so a clean-up runs after each scan and each library delete. | [Phase 2B Step 6](../roadmap/phase-2b-library-and-metadata.md#step-6--run-scans-in-the-background). |
| 5 | Nothing stops a movie in a Music library. | The scanner enforces each library's type, and tells the owner what it skipped and why. | [Phase 2B Steps 2 and 5](../roadmap/phase-2b-library-and-metadata.md#step-2--scanner-part-1-find-files-and-notice-changes). |
| 6 | How does a chat message point at a shared media item? | Three nullable columns (`SharedMovieId`, `SharedEpisodeId`, `SharedTrackId`), at most one set, `set null` on delete. Same pattern as `MediaFiles`, and a deleted item can never leave a dangling link. | [Phase 6 Step 4](../roadmap/phase-6-social-and-customization.md#step-4--chat-data-model-sqlite). |
| 7 | Should `members/{uid}` copy the display name? | No. No name is ever copied into a document that won't be updated when it changes. Names are read from `users/{uid}`; the server's own name is sent with every heartbeat; and a profile change raises `membershipVersion` so every Server re-syncs its cached copy. | [Phase 2A Steps 3, 7, 9, and 10](../roadmap/phase-2a-firebase-hub.md#step-3--design-the-firestore-data-model). |
