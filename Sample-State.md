```
  entities: {
    users: {
      1: {
        id: 1,
        username: "terrence quailsegg",
        bookshelf_id: [1,3,2]

      },
      1: {
        id: 2,
          username: "emily merryfeather",
          bookshelf_id: [1, 3, 2]

      }
    },
    books: {
      1: {
        id: 1,
        title: "Le Trois Mousquetaires"
        author: "Alexandre Dumas",
        description: "Les Trois Mousquetaires forment le plus divertissant des romans d’aventures. Leurs personnages, Athos, Porthos, Aramis et d’Artagnan, sont sortis des bibliothèques pour descendre dans la rue. Ils ont enseigné l’insolence et l’amitié à beaucoup de jeunes Français qui ont aussi découvert les fatalités de l’amour en rêvant aux belles épaules de Milady et à ses regards de perdition",
        pages: 617,
        published_date: 3333,
        review_id: 3
      },
      2: {
        id: 2,
        title: "Les Deux Mousquetaires",
        author: "Alexandre TwoMas",
        description: "Comme les Troues Mousquetaires, mais un plus mince.",
        pages: 612,
        published_date: 3333

      }
    },
    comments: {
      1:{
        id: 1,
        content: "Good review, edgerton. This comment is not a review!",
        author_id: 1,
        review_id: 1
      }
    },
    reviews: {
      1: {
        id: 1,
        comment_id: 1,
        content: "Je trouve que les Trois Mousquetaries est un peux trop long, mais c'est amusant.",
        book_id: 1,
        rating: 4,
        author_id: 1 //refers to user, not author of book 
      }
    },
    bookshelf: {
      1: {
        book_id: 1,
        title: "favorite books written while eating cherries",
        description: "these are all the best books whose authors you can just tell were eating cherries"
      }
    }
  }
