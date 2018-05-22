### Project workflow

![Project workflow](https://github.com/eea/nfi-search/blob/master/workflow.png)

```"store and search documents (1st phase)"{
  "bulk import"{
    metadata,
    files;
  },
  "manual input"{
    "data entry";
  },
  database,
  "media server",
  "search engine",
  "user interface": 
    search metadata/files
    view charts/statistics;

  metadata -> ]join;
  files -> ]join;
  ]join -> database;
  ]join -> "search engine";

  files -> "media server";

  "data entry" -> ]join;
  "data entry" -> "media server";

  "search engine" -> "user interface";
  "media server" -> "user interface";
  database -> "user interface";
};

"media server" -> "custom convertors": convert and aggregate data from similar documents (2nd phase);
"custom convertors" -> "noSQL database";
"noSQL database" -> "data aggregation";
"data aggregation" -> "charts/statistics";
"charts/statistics" -> "user interface";
```