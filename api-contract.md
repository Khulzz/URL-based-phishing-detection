# API Contract

### Endpoints & Payloads

```json
{
  "/api/predict": {
    "method": "POST",
    "request": { "url": "string" },
    "response_phishing": {
      "status": "success",
      "is_phishing": true,
      "confidence_score": 0.96,
      "threat_type": "typosquatting",
      "shap_explanation": {
        "highlight_substring": "string",
        "feature_weights": []
      }
    },
    "response_safe": {
      "status": "success",
      "is_phishing": false,
      "confidence_score": 0.01,
      "threat_type": "safe",
      "shap_explanation": null
    }
  },
  "/api/admin/whitelist": {
    "method": "POST",
    "request": { "admin_token": "string", "action": "add/remove", "url": "string" },
    "response": { "status": "success", "message": "string" }
  },
  "global_error": {
    "status": "error",
    "error_code": "string",
    "message": "string"
  }
}