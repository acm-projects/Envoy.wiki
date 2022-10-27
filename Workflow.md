```mermaid
graph LR
    A[Upload Video] -- Link text --> B((Amazon S3)) -- Amazon Transcribe --> C(English.srt File) 
    -- Amazon Translate --> D(Translated .srt file) -- Amazon Polly --> E(Envoy Algorithm) --> B

    
    
```

A --> C(Round Rect)
    B --> D{Rhombus}