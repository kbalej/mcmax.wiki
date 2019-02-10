* ID - unique key - fast SQL
* parentID - 3D 
* masterID - 2D - index - fast SQL
* TS - multiuser 
* user - access control
* sequence
* name - index - fast SQL
* date - index - fast SQL
* infoJSON - flexibility
-----
* modules
* forms
* pages
* fields
* tables
* columns
* users

-----

 CREATE NONCLUSTERED INDEX [idx_KB_users_masterID] ON [dbo].[KB_users] ( [masterID] ASC )WITH (STATISTICS_NORECOMPUTE = OFF, DROP_EXISTING = OFF, ONLINE = OFF) ON [PRIMARY]

-----

 CREATE TABLE [dbo].[KB_users](
	[ID] [uniqueidentifier] NOT NULL,
	[masterID] [nvarchar](50) NULL,
	[parentID] [nvarchar](150) NULL,     // can be concatenated 
	[sequence] [int] NULL,
	[ts] [timestamp] NULL,
	[user] [uniqueidentifier] NULL,
	[name]  AS (json_value([infoJSON],'$.name')),
	[date]  AS (json_value([infoJSON],'$.date')),
	[infoJSON] [nvarchar](max) NULL,
 CONSTRAINT [PK_KB_users] PRIMARY KEY CLUSTERED 
(
	[ID] ASC
)WITH (STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF) ON [PRIMARY]
) ON [PRIMARY] TEXTIMAGE_ON [PRIMARY]
GO

ALTER TABLE [dbo].[KB_users]  WITH CHECK ADD  CONSTRAINT [Content JSON] CHECK  ((isjson([infoJSON])>(0)))
GO

ALTER TABLE [dbo].[KB_users] CHECK CONSTRAINT [Content JSON]
GO

