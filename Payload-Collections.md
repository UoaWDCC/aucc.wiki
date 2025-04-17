# Payload Collections Documentation

## Users Collection

Primary collection that defines admin users.

### Fields

| Field Name | Type  | Required | Description                          |
| ---------- | ----- | -------- | ------------------------------------ |
| name       | Text  | No       | User's display name                  |
| email      | Email | Yes\*    | User's email address (added by auth) |
| createdAt  | Date  | Yes      | Timestamp of creation                |
| updatedAt  | Date  | Yes      | Timestamp of last update             |

## Media Collection

Handles file and image uploads with S3 storage integration.

### Fields

| Field Name | Type | Required | Description                        |
| ---------- | ---- | -------- | ---------------------------------- |
| alt        | Text | No       | Alternative text for accessibility |

### Image Sizes Configuration

| Size Name | Dimensions | Crop   | Purpose                       |
| --------- | ---------- | ------ | ----------------------------- |
| thumbnail | 300x300    | center | Admin thumbnails and previews |
| small     | 800x600    | none   | General website usage         |
| medium    | 1280x720   | none   | Standard content display      |
| large     | 1920x1080  | none   | Full-width and hero images    |

**Additional Notes:**

- Public read access, but authenticated access required for create/update/delete
- Uses 'thumbnail' size as thumbnail in admin UI
- Integrated with S3 for storage, and served with CloudFront. The CF file url is defined in the payload config.

## Rivers Collection

Stores information about river locations and their characteristics.

### Fields

| Field Name  | Type            | Required | Description                                   |
| ----------- | --------------- | -------- | --------------------------------------------- |
| name        | Text            | No       | Name of the river                             |
| grade       | Number          | No       | Difficulty rating of the river                |
| description | Text            | No       | Detailed description of the river             |
| image       | Upload Relation | No       | Reference to an image in the Media collection |

## Technical Implementation Details

### Common Features

- All collections use PostgreSQL for data storage
- S3 storage integration with CloudFront CDN for media files
- Authentication and access control built into each collection

### Access Patterns

| Collection | Create | Read   | Update | Delete |
| ---------- | ------ | ------ | ------ | ------ |
| Users      | Auth   | Auth   | Auth   | Auth   |
| Media      | Auth   | Public | Auth   | Auth   |
| Rivers     | Auth   | Public | Auth   | Auth   |

Where:

- Auth: Requires authenticated user
- Public: Available to anyone
