# Database Schema


## `users`
|column name      |data type|details              |
|---	          |:-:      |--:                  |
|`id`             |integer  |not null, primary key|
|`username`       |string   |not null             |
|`email`          |string   |not null             |
|`password_digest`|string   |not null             |
|`created_at`     |timestamp|not null             |
|`updated_at`     |timestamp|not null             |

* index on `username, unique: true`
* index on `session_token, unique: true`

***


## `artists`
|column name      |data type|details              |
|---              |:-:      |--:                  |
|`id`             |integer  |not null, primary key|
|`name`           |string   |not null             |
|`created_at`     |timestamp|not null             |
|`updated_at `    |timestamp|not null             |

* index on `name`

***

## `albums`
|column name      |data type|details              |
|---              |:-:      |--:                  |
|`id`             |integer  |not null, primary key|
|`name`           |string   |not null             |
|`artist_id`      |integer  |not null             |
|`created_at`     |timestamp|not null             |
|`updated_at`     |timestamp|not null             |

* `artist_id` references `artist`
* index on `artist_id`

***

## `songs`
|column name      |data type|details              |
|---              |:-:      |--:                  |
|`id`             |integer  |not null, primary key|
|`name`           |string   |not null             |
|`artist_id`      |integer  |not null             |
|`album_id`       |integer  |not null             |
|`created_at`     |timestamp|not null             |
|`updated_at`     |timestamp|not null             |

* `artist_id` references `artist`
* `album_id` references `album`
* index on `artist_id`
* index on `album_id`

***

## `lyrics`
|column name      |data type|details              |
|---              |:-:      |--:                  |
|`id`             |integer  |not null, primary key|
|`body`           |string   |not null             |
|`song_id`        |integer  |not null             |
|`created_at`     |timestamp|not null             |
|`updated_at`     |timestamp|not null             |

* `song_id` references `songs`
* index on `song_id`

***

## `annotations`
|column name      |data type|details              |
|---              |:-:      |--:                  |
|`id`             |integer  |not null, primary key|
|`body`           |string   |not null             |
|`user_id`        |integer  |not null             |
|`song_id`        |integer  |not null             |
|`created_at`     |timestamp|not null             |
|`updated_at`     |timestamp|not null             |

* `user_id` references `user`
* `song_id` references `song`
* index on `user_id`
* index on `song_id`

***

## `comments`
|column name      |data type|details              |
|---              |:-:      |--:                  |
|`id`             |integer  |not null, primary key|
|`body`           |string   |not null             |
|`user_id`        |integer  |not null             |
|`song_id`        |integer  |not null             |
|`created_at`     |timestamp|not null             |
|`updated_at`     |timestamp|not null             |

* `user_id` references `user`
* `song_id` references `song`
* index on `user_id`
* index on `song_id`


***

## `upvotes`
|column name      |data type|details              |
|---              |:-:      |--:                  |
|`id`             |integer  |not null, primary key|
|`user_id`        |integer  |not null             |
|`annotation_id`  |integer  |not null             |

* `user_id` references `user`
* `annotation_id` references `annotations`
* index on `user_id`
* index on `annotation_id`