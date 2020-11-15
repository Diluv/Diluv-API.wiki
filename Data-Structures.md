# Data Structures
The Diluv REST API uses a few common data structures across all of our responses. You can learn more about these data structures here.

## SlugName
The data structure for a SlugName includes the slug identifier and the display name for another data type. These are used throughout the API to represent various links and relations between different data structures.

| Property | Type   | Description                                                                   |
|:---------|:-------|:------------------------------------------------------------------------------|
| slug     | String | An identifier for the referenced data. It is used in URLs and some API calls. |
| name     | String | The display name of the game.                                                 |

### Example

```json
{
    "slug": "a-slug-name",
    "name": "The Name of the Slug"
}
```

## Game
The data structure for a Game describes important information about the game itself. It also includes important information about how the Diluv platform can interact with the game.

| Property           | Type          | Description                                                                                                                  |
|:-------------------|:--------------|:-----------------------------------------------------------------------------------------------------------------------------|
| url                | String        | The official URL for the game. In some cases this may just be the storefront page.                                           |
| logoURL            | ???           |                                                                                                                              |
| projectTypes       | [ProjectType[]](https://github.com/Diluv/Diluv-API/wiki/Data-Structures#projecttype) | An array of supported project types.                                                                                         |
| versions           | [GameVersion[]](https://github.com/Diluv/Diluv-API/wiki/Data-Structures#gameversion) | An array of supported game versions.                                                                                         |
| defaultProjectType | String        | The slug of the default project type. In the site this is used to determine what the first page is when you click on a game. |
| slug               | String        | An identifier for the game that is used in URLs and some API calls.                                                          |
| name               | String        | The proper display name for the game.                                                                                        |

## ProjectType
The data structure for a ProjectType defines a supported project type for a given game.

| Property | Type       | Description                                                                 |
|----------|------------|-----------------------------------------------------------------------------|
| slug     | String     | An identifier for the project type that is used in URLs and some API calls. |
| name     | String     | The display name of the project type.                                       |
| game     | [SlugName](https://github.com/Diluv/Diluv-API/wiki/Data-Structures#slugname)   | Reference data for the game that this is for.                               |
| loaders  | [SlugName[]](https://github.com/Diluv/Diluv-API/wiki/Data-Structures#slugname) | Reference data for the supported loader formats.                            |
| tags     | [SlugName[]](https://github.com/Diluv/Diluv-API/wiki/Data-Structures#slugname) | Reference data for the supported project tags/categories.                   |

### Example
```json
{
    "slug": "type-slug",
    "name": "The name of the Slug",
    "game": {
        "slug": "game-slug",
        "name": "The Name of the Game"
    },
    "loaders": [
        {
            "slug": "loader-slug",
            "name": "The Slug Name"
        }
    ],
    "tags": [
        {
            "slug": "a-tag-slug",
            "name": "A Tag Name"
        }
    ]
}
```

## GameVersion
The data structure for a GameVersion includes the relevant information about a specific version of a game. This information is only accurate to the degree necessary for our systems to function. For example the release date of a version may be off by a few hours, or even days. 

| Property | Type   | Description                        |
|----------|--------|------------------------------------|
| version  | String | The version string.                |
| type     | String | The type of version this was.      |
| released | Long   | The time the version was released. |

### Example
```json
{
    "version": "0.10.12a",
    "type": "alpha",
    "released": 1242511200000
}

