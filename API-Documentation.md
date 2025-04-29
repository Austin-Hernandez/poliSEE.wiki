# API Documentation

## Purpose:
Document the Web APIs and your own cloud functions used by the app, including endpoints, request methods, and data formats.
Gemini:
- Integrated into FlutterFlow through their Agents feature. 
- Internal Description: summarizes what role the agent is meant to perform to the developer.
- System Message: tells the agent how it should response.
- Request Option: data type of the input (text, image, audio, and/or video)
- Response Type: data type of the output (text, markdown, JSON)
- Preloaded Messages: Simulated requests and responses so that the Agent knows specifically how to respond to specific requests.

GNews: Returns news article URLs based on the query inputted by the admin
- Query Parameters:
  - q - The search query itself (depends on user input)
  - lang - The language in which the returned articles should be written (English)
  - country - The country from which the returned articles should be sourced (United States)
  - max - The maximum number of articles that can be returned (16)
  - in - Which parts of the article should be searched for the query (title and description)
  - nullable (false)
  - sortBy (publishedAt, i.e. latest firt)

## API Endpoints:
GNews: https://gnews.io/api/v4/search?q=example&apikey=<key> searches by a certain query.

## Request and Response Formats:
q = "Obama"
```
{
  "totalArticles": 6213,
  "articles": [
    {
      "title": "Today in History: Barack Obama denounces Rev. Jeremiah Wright",
      "description": "On April 29, 2008, Democratic presidential hopeful Barack Obama denounced his former pastor, the Rev. Jeremiah Wright, for what he termed “divisive and destructive” remarks on race.",
      "content": "Today is Tuesday, April 29, the 119th day of 2025. There are 246 days left in the year.\nToday in history:\nOn April 29, 2008, Democratic presidential hopeful Barack Obama denounced his former pastor, the Rev. Jeremiah Wright, for what he termed “divis... [1518 chars]",
      "url": "https://www.chicagotribune.com/2025/04/29/today-in-history-barack-obama-denounces-rev-jeremiah-wright/",
      "image": "https://www.chicagotribune.com/wp-content/uploads/migration/2013/01/21/NTD6FD2R35EZJKZ2QHFVTGJW6I.jpg?w=1024&h=670",
      "publishedAt": "2025-04-29T09:00:03Z",
      "source": {
        "name": "Chicago Tribune",
        "url": "https://www.chicagotribune.com"
      }
    },
    {
      "title": "Things Barack and Michelle Obama Have Admitted About Their Marriage Over Time",
      "description": "Want to know what Former President Barack Obama and Former First lady Michelle Obama have revealed about their marriage over the years? Read on for more.",
      "content": "Former President Barack Obama and his wife, Michelle Obama, are two of America’s most celebrated couples. However, the tabloids have constantly scrutinized their personal lives.\nWhile it’s just a downside of fame, in recent times, the duo has faced n... [3698 chars]",
      "url": "https://www.inquisitr.com/things-barack-and-michelle-obama-have-admitted-about-their-marriage-over-time",
      "image": "https://www.inquisitr.com/wp-content/uploads/2025/04/Barack-and-Michelle-Obama-Then-vs-Now-1.jpg",
      "publishedAt": "2025-04-27T20:26:02Z",
      "source": {
        "name": "The Inquisitr",
        "url": "https://www.inquisitr.com"
      }
    },
    {
      "title": "Michelle Obama Says She’s Angrier Than Her White Friends-What Fuels Her Hidden Rage?",
      "description": "Michelle Obama addressed the stereotype that Black women are naturally irate, emphasizing the generational Black family norm of emotional repression.",
      "content": "Michelle Obama, the former first lady, talked openly about the psychological harm and internalized stress that Black women experience, stating that she is “probably less light than many of [her] white female friends.”\nShe discussed the stereotype of ... [3796 chars]",
      "url": "https://www.inquisitr.com/michelle-obama-says-shes-angrier-than-her-white-friends-what-fuels-her-hidden-rage",
      "image": "https://www.inquisitr.com/wp-content/uploads/2025/04/Michelle-Obama-Says-Shes-Angrier-Than-Her-White-Friends.jpg",
      "publishedAt": "2025-04-27T14:49:06Z",
      "source": {
        "name": "The Inquisitr",
        "url": "https://www.inquisitr.com"
      }
    },
    {
      "title": "Biden to attend Pope Francis' funeral",
      "description": "Pope Francis began his papacy in 2013 during the Obama administration, but former President Barack Obama is not planning to attend, according to a spokesman.",
      "content": "Former President Joe Biden, who maintained a close working and personal relationship with Pope Francis dating back to the late pontiff's visit to the United States in 2015, will attend the papal funeral Saturday in Vatican City, Biden's office confir... [1701 chars]",
      "url": "https://www.cbsnews.com/news/biden-expected-to-attend-pope-francis-funeral-sources-say/",
      "image": "https://assets1.cbsnewsstatic.com/hub/i/r/2025/04/25/a01a2a81-6232-4cb9-b63f-159c63e450b7/thumbnail/1200x630g2/f203ec7ea8783a0bdeec60e3b4fa1386/gettyimages-2157598867.jpg?v=8e9dede207b29c97b32974c53e32aabc",
      "publishedAt": "2025-04-25T18:24:26Z",
      "source": {
        "name": "CBS News",
        "url": "https://www.cbsnews.com"
      }
    },
    {
      "title": "Michelle Obama Talks Skipping Trump’s Inauguration And The Power Of Saying No",
      "description": "In a candid conversation with actress Taraji P. Henson on her podcast \"IMO,\" which she co-hosts with her brother Craig Robinson, Mrs. Obama opened up about the emotional and personal weight behind her decision to skip President Donald Trump's inauguration in January.",
      "content": "(Photo by Marcus Ingram/Getty Images)\nFormer First Lady Michelle Obama is done being everything for everyone—at the expense of herself.\nIn a candid conversation with actress Taraji P. Henson on her podcast “IMO,” which she co-hosts with her brother C... [2811 chars]",
      "url": "https://www.essence.com/news/michelle-obama-talks-power-of-saying-no/",
      "image": "https://www.essence.com/wp-content/uploads/2024/02/cropped-essence-legacy-512-32x32.png",
      "publishedAt": "2025-04-25T13:46:32Z",
      "source": {
        "name": "Essence",
        "url": "https://www.essence.com"
      }
    },
    {
      "title": "Barack, Michelle Obama spotted together for first time in months",
      "description": "Barack and Michelle Obama were spotted together at a restaurant in Washington, DC, after shutting down divorce rumors. The couple was last seen together in December 2024.",
      "content": "The Obamas hit the town after shutting down divorce rumors.\nBarack and Michelle Obama were recently spotted on a date night in Washington, DC — their first public outing together since December 2024.\nA fellow patron at Italian restaurant Osteria Mozz... [3760 chars]",
      "url": "https://pagesix.com/2025/04/22/celebrity-news/barack-michelle-obama-spotted-together-for-first-time-in-months/",
      "image": "https://pagesix.com/wp-content/uploads/sites/3/2025/04/103098748.jpg?quality=75&strip=all&w=1024",
      "publishedAt": "2025-04-22T14:00:08Z",
      "source": {
        "name": "Page Six",
        "url": "https://pagesix.com"
      }
    },
    {
      "title": "'Shallow' Meghan Markle is trying to be next Beyoncé, Michelle Obama: royal expert",
      "description": "\"Enormously shallow\" Meghan Markle is trying to be the next Beyoncé or Michelle Obama, according to Princess Diana biographer Tina Brown.",
      "content": "Meghan Markle’s “panic-stricken” business approach isn’t serving her, according to a royal biographer.\nFormer Vanity Fair editor Tina Brown blasted the Duchess of Sussex for “trying to be a sort of instant Beyoncé or instant Michelle Obama” with back... [3220 chars]",
      "url": "https://pagesix.com/2025/04/22/royal-family/shallow-meghan-markle-is-trying-to-be-next-beyonce-michelle-obama-royal-expert/",
      "image": "https://pagesix.com/wp-content/uploads/sites/3/2025/04/meghan-7.jpg?quality=75&strip=all&w=1024",
      "publishedAt": "2025-04-22T13:27:07Z",
      "source": {
        "name": "Page Six",
        "url": "https://pagesix.com"
      }
    },
    {
      "title": "'You can boo': Deep red crowd buries GOP lawmaker as he connects Obama to DOGE",
      "description": "A recent town hall meeting by U.S. Rep. Byron Donalds (R-FL) appeared just as fiery as that of other Republicans.Groans began as Donalds explained how South African billionaire Elon Musk's Department of Government Efficiency (DOGE) was “going through every agency and they’re examining any contracts ...",
      "content": "A recent town hall meeting by U.S. Rep. Byron Donalds (R-FL) appeared just as fiery as that of other Republicans .\nGroans began as Donalds explained how South African billionaire Elon Musk's Department of Government Efficiency (DOGE) was “going throu... [1862 chars]",
      "url": "https://www.rawstory.com/you-can-boo-deep-red-crowd-buries-gop/",
      "image": "https://www.rawstory.com/media-library/image.png?id=56143283&width=1200&height=600&coordinates=0%2C59%2C0%2C60",
      "publishedAt": "2025-04-22T10:50:50Z",
      "source": {
        "name": "Raw Story",
        "url": "https://www.rawstory.com"
      }
    },
    {
      "title": "Megyn Kelly Slams Barack And Michelle Obama's Marriage",
      "description": "The former Fox News host raised doubts about Michelle Obama's recent effort to shut down divorce speculations.",
      "content": "LOADING ERROR LOADING\nMegyn Kelly has doubts about former first lady Michelle Obama’s efforts to shut down those unfounded divorce rumors.\nOn Saturday’s episode of her SiriusXM radio show, Kelly called Michelle Obama’s recent comments on her relation... [4145 chars]",
      "url": "https://www.huffpost.com/entry/megyn-kelly-barack-michelle-obama-marriage_n_68065e58e4b0e8c29aa4e9b5",
      "image": "https://img.huffingtonpost.com/asset/68066c891900002400a5e1c7.jpeg?cache=ZRvRHoiR0g&ops=1200_630",
      "publishedAt": "2025-04-21T19:02:10Z",
      "source": {
        "name": "The Huffington Post",
        "url": "https://www.huffpost.com"
      }
    },
    {
      "title": "Ex-Obama aide doesn't ‘want to hear’ from Biden right now as 'enraging' new details about cover-up emerge",
      "description": "Former Obama aide Tommy Vietor has no interest in hearing from former President Joe Biden as more alleged details emerge about how his administration hid his decline.",
      "content": "Former Obama aide Tommy Vietor has no interest in hearing from former President Joe Biden as more alleged details emerge about how his administration hid his decline.\nBiden took shots at the Trump administration’s Social Security policies in his firs... [2366 chars]",
      "url": "https://nypost.com/2025/04/18/media/ex-obama-aide-doesnt-want-to-hear-from-biden-right-now-as-enraging-new-details-about-cover-up-emerge/",
      "image": "https://nypost.com/wp-content/uploads/sites/2/2025/04/102936744.jpg?quality=75&strip=all&w=1024",
      "publishedAt": "2025-04-18T21:02:52Z",
      "source": {
        "name": "New York Post",
        "url": "https://nypost.com"
      }
    }
  ]
}
```

## Authentication
We have our API key stored in Flutterflow.