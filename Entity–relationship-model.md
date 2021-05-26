````
User {
public string Firstname {get; set;}
public list<Likes> likes {get; set;}
public list<Hamburgers> Burgers {get; set;}
public list<comments> comment {get; set;}
}

Likes {
public int Up {get; set;}
public int Down {get; set;}
public User user{get; set;}
public list<Hamburgers> Burgers {get; set;}
}

Hamburgers{
public int Id {get; set;}
public list<likes> Likes {get; set;}
public User user {get; set;}
public List<Comments> comment {get; set;}
}

Comments {
public int id {get; set;}
public string comment {get; set;}
public User user {get; set;}
public Hamburger Burger {get; set;}
}
````