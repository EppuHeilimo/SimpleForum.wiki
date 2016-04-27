# Tietokannan ER-kaavio
Kaavio on tehty tietokannat -kurssilla, kuten on myös itse tietokanta, joten kaavio on täydellisempi kuin suunnittelu -kurssille tarvisi. 
![ER](http://student.labranet.jamk.fi/~H8566/SimpleForum/Tietokanta%20ER/Forum%20ER.png)

# Tietokannan luontilauseet
    Create table Board
    (
    ID int AUTO_INCREMENT not null,
    BoardName nvarchar(30) not null,
    BoardDescription nvarchar(255) not null, 
     
    constraint PK_board_key primary key (id),
    constraint UQ_board_name unique (BoardName)
    );



    Create table Thread
    (
    ID int AUTO_INCREMENT not null,
    ThreadName nvarchar(30) not null,
    ViewCount int not null, 
    PostCount int not null,
    CreateDate date not null,
    ThreadLink nvarchar(50) not null,
    /* booleans, anything but 0 is True */
    Sticky tinyint(1) not null,
    Locked tinyint(1) not null,
    FK_Board int not null,
    constraint FK_Thread_Board
    foreign key (FK_Board) references Board(id),
    constraint PK_thread_key primary key (id),
    constraint UQ_thread_name unique (ThreadName)
    );



    create table ForumUser
    (
    ID int AUTO_INCREMENT not null,
    JoinDate date not null,
    Name nvarchar(16) not null,
    /*Password hash*/
    PassHash nvarchar(255) not null,
    LastLogin date not null,
    Email nvarchar(50) not null,
    
    constraint PK_user_key primary key (id),
    constraint UQ_user_name unique (Name),
    constraint UQ_user_email unique (Email)
   
    );
 
    create table Post
    (
    ID int AUTO_INCREMENT not null,
    PostDate datetime not null,
    PostName nvarchar(16) not null,
    PostMessage nvarchar(255) not null,
    FK_Thread int not null,
    FK_User int not null,
    
    constraint PK_post_key primary key (id),
    constraint FK_post_thread
    foreign key (FK_Thread) references Thread(id),
    constraint FK_post_user 
    foreign key (FK_User) references ForumUser(id)
     
    );

    create table AccessLevel
    (
    ID int AUTO_INCREMENT not null,
    
    /*Access Level*/
    ALevel int not null,
      
    constraint PK_accesslevel_key primary key (id)
     
    );

    create table Moderator
    (
    ID int AUTO_INCREMENT not null,
    
    FK_Board int not null,
    FK_User int not null,
    FK_AccessLevel int not null,
      
    constraint PK_moderator_key primary key (id),
    constraint FK_moderator_user
    foreign key (FK_User) references ForumUser(id),
    constraint FK_moderator_board
    foreign key (FK_Board) references Board(id),
    constraint FK_moderator_level
    foreign key (FK_AccessLevel) references AccessLevel(id)
     
    );`