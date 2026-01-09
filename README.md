# Google Cloud Speech-to-Text Transcription Lab

## Project Overview
This hands-on lab demonstrates how to use Google Cloud's Speech-to-Text API to transcribe audio files into text. The experiment focuses on making API calls to convert speech in multiple languages, showcasing the API's capabilities in real-world scenarios.

## Lab Objectives
- Create and configure a Speech-to-Text API request
- Call the Speech API using curl commands
- Transcribe audio files in different languages (English and French)
- Understand API request/response structures and parameters
- Work with synchronous speech recognition

## Solution Architecture

### Approach
The solution follows a straightforward pattern:
1. **Authentication Setup:** Create an API key for authentication
2. **Request Configuration:** Build JSON request with audio parameters
3. **API Invocation:** Call the Speech-to-Text API endpoint
4. **Response Processing:** Handle and interpret transcription results

### Key Components
1. **Google Cloud Speech-to-Text API:** Core service for speech recognition
2. **Cloud Storage:** Hosts sample audio files
3. **Compute Engine VM:** Provides SSH environment for API testing
4. **API Key:** Authentication mechanism for API access

## Implementation Steps

### 1. Environment Setup
```bash
# Set API key environment variable
export API_KEY=<YOUR_API_KEY>
```

### 2. Request Configuration
Created `request.json` with configuration parameters:
- **Encoding:** FLAC format
- **Language Code:** Specified language (en-US, fr, etc.)
- **Audio URI:** Cloud Storage path to audio file

### 3. API Calls
**English Transcription:**
```bash
curl -s -X POST -H "Content-Type: application/json" \
  --data-binary @request.json \
  "https://speech.googleapis.com/v1/speech:recognize?key=${API_KEY}" > result.json
```

**French Transcription:**
Modified `languageCode` to "fr" and audio URI to French sample file

## Key Configurations

### API Request Structure
```json
{
  "config": {
    "encoding": "FLAC",
    "languageCode": "en-US",
    "sampleRateHertz": 16000,
    "enableWordTimeOffsets": true
  },
  "audio": {
    "uri": "gs://cloud-samples-data/speech/brooklyn_bridge.flac"
  }
}
```

### Supported Parameters
- **Encoding Types:** FLAC, LINEAR16, MULAW, AMR, AMR_WB, OGG_OPUS
- **Language Support:** 100+ languages and variants
- **Model Selection:** Default, video, phone_call, command_and_search
- **Output Options:** Confidence scores, word time offsets, multiple alternatives

## Results

### English Transcription Output
```json
{
  "results": [{
    "alternatives": [{
      "transcript": "how old is the Brooklyn Bridge",
      "confidence": 0.98216057
    }],
    "resultEndTime": "1.770s",
    "languageCode": "en-us"
  }],
  "totalBilledTime": "15s"
}
```

### French Transcription Output
```json
{
  "results": [{
    "alternatives": [{
      "transcript": "maître corbeau sur un arbre perché...",
      "confidence": 0.93855613
    }],
    "resultEndTime": "12.630s",
    "languageCode": "fr-fr"
  }],
  "totalBilledTime": "15s"
}
```

## Screenshots & Diagrams

### Lab Architecture
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────────┐
│   Audio Files   │───▶│  Cloud Storage   │───▶│  Speech-to-Text API │
│   (Cloud Storage)│    │                  │    │                     │
└─────────────────┘    └──────────────────┘    └──────────┬──────────┘
                                                           │
┌─────────────────┐    ┌──────────────────┐               │
│  Compute Engine │───▶│     API Key      │───────────────┘
│   (SSH Access)  │    │  Authentication  │
└─────────────────┘    └──────────────────┘
<img width="278" height="503" alt="Screenshot 2026-01-09 204704" src="https://github.com/user-attachments/assets/62b806a0-d93d-4a1e-a18d-51e51c0eab5c" />
<img width="316" height="646" alt="Screenshot 2026-01-09 204517" src="https://github.com/user-attachments/assets/b418413e-e0d4-4a5b-8d77-a5f0d03bf356" />
<img width="1905" height="839" alt="Screenshot 2026-01-09 204435" src="https://github.com/user-attachments/assets/8c529d3d-d421-4c87-9bc3-d5db0a012e48" />
<img width="1466" height="845" alt="Screenshot 2026-01-09 204229" src="https://github.com/user-attachments/assets/9f00f40e-ef83-47fd-8e53-10ec3e966896" />
<img width="1694" height="657" alt="Screenshot 2026-01-09 204120" src="https://github.com/user-attachments/assets/7198742b-26ca-40c5-b344-dc955079288c" />




### API Response Flow
1. **Input:** Audio file (FLAC format)
2. **Processing:** Speech recognition with language-specific models
3. **Output:** Text transcription with confidence scores
4. **Metadata:** Processing time, language detection

## Important Notes

### Quotas and Limits
- Free tier includes 60 minutes of audio processing per month
- Request size limits: Synchronous (≤1 minute), Asynchronous (≤480 minutes)
- Rate limits apply to API requests

### Best Practices
1. **Audio Quality:** Use high-quality audio for better accuracy
2. **Language Specification:** Always specify language code for better results
3. **Error Handling:** Implement retry logic for failed requests
4. **Security:** Store API keys securely, rotate regularly

### Cost Considerations
- Pricing based on audio duration processed
- Different rates for video, phone call, and default models
- No charge for API requests under free tier limits

## Relevant Documentation

### Google Cloud Resources
- [Speech-to-Text API Documentation](https://cloud.google.com/speech-to-text/docs)
- [Supported Languages List](https://cloud.google.com/speech-to-text/docs/languages)
- [API Quotas and Limits](https://cloud.google.com/speech-to-text/quotas)
- [Audio Encoding Reference](https://cloud.google.com/speech-to-text/docs/encoding)
- [Pricing Information](https://cloud.google.com/speech-to-text/pricing)

### Sample Files Used
- English: `gs://cloud-samples-data/speech/brooklyn_bridge.flac`
- French: `gs://cloud-samples-data/speech/corbeau_renard.flac`

## Next Steps
1. **Advanced Features:** Explore speaker diarization, word-level timestamps
2. **Real-time Processing:** Implement streaming recognition
3. **Integration:** Connect with other GCP services (Cloud Functions, App Engine)
4. **Custom Models:** Train custom speech recognition models
5. **Multi-language Detection:** Implement automatic language detection

## Troubleshooting
- **Authentication Errors:** Verify API key is correctly set in environment variable
- **Encoding Issues:** Ensure audio format matches specified encoding
- **Language Mismatch:** Confirm language code matches audio content
- **Permission Problems:** Check Cloud Storage bucket permissions for audio files

---
*Note: This lab uses temporary Google Cloud credentials. For production use, implement proper authentication and security measures.*
