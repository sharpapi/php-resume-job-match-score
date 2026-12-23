![SharpAPI GitHub cover](https://sharpapi.com/sharpapi-github-laravel-bg.jpg "SharpAPI PHP Client")

# PHP Resume/CV and Job Description Match Score

## 🎯 Instantly evaluate how well a candidate's resume aligns with your job descriptions — powered by SharpAPI AI.

Supported resume files - **11 file formats**: **DOC, DOCX, TXT, RTF, PDF, JPG, JPEG, JPE, PNG, TIFF, TIF**

And yes - it handles those **flattened PDFs** where the entire resume is just images instead of text.

[![Latest Version on Packagist](https://img.shields.io/packagist/v/sharpapi/php-resume-job-match-score.svg?style=flat-square)](https://packagist.org/packages/sharpapi/php-resume-job-match-score)
[![Total Downloads](https://img.shields.io/packagist/dt/sharpapi/php-resume-job-match-score.svg?style=flat-square)](https://packagist.org/packages/sharpapi/php-resume-job-match-score)

Check the full documentation on the [Resume/CV Job Match Scoring API](https://sharpapi.com/en/catalog/ai/hr-tech/resume-cv-job-match-score) page.

---

## Quick Links

| Resource | Link |
|----------|------|
| **Main API Documentation** | [Authorization, Webhooks, Polling & More](https://documenter.getpostman.com/view/31106842/2s9Ye8faUp) |
| **Postman Documentation** | [View Docs](https://documenter.getpostman.com/view/31106842/2sBXVeGsaF) |
| **Product Details** | [SharpAPI.com](https://sharpapi.com/en/catalog/ai/hr-tech/resume-cv-job-match-score) |
| **SDK Libraries** | [GitHub - SharpAPI SDKs](https://github.com/sharpapi) |

---

## Requirements

- PHP >= 8.0

---

## Installation

### Step 1. Install the package via Composer:

```bash
composer require sharpapi/php-resume-job-match-score
```

### Step 2. Visit [SharpAPI](https://sharpapi.com/) to get your API key.

---

## Laravel Integration

Building a Laravel application? Check the Laravel package version: https://github.com/sharpapi/laravel-resume-job-match-score

---

## What it does

This package sends a resume file and a job description to the SharpAPI AI endpoint and returns a structured JSON scoring output based on 20+ compatibility factors:

- Skills match
- Experience and industry relevance
- Education and certifications
- Soft skills, language, cultural fit
- Stability score and more

Perfect for recruiters, ATS platforms, and job-matching tools.

---

## Usage (Pure PHP)

```php
<?php

require __DIR__ . '/vendor/autoload.php';

use SharpAPI\ResumeMatchScore\ResumeMatchScoreClient;
use GuzzleHttp\Exception\GuzzleException;

$resumePath     = __DIR__ . '/resume.pdf'; // make sure this file exists
$jobDescription = 'We are hiring a PHP Developer with Laravel experience…';
$language       = 'English';

// Optional scoring directives (max 5000 chars). See "Context directives" below.
$context = <<<CTX
EMPHASIZE: backend scalability
DEEMPHASIZE: frontend frameworks
CREDIT: AWS
CTX;

$client = new ResumeMatchScoreClient(apiKey: 'your_api_key_here');

try {
    $statusUrl = $client->matchResumeToJob(
        $resumePath,
        $jobDescription,
        $language,         // optional – English is default
        $context           // optional – pass null to omit
    );

    // Optionally adjust polling settings
    $client->setApiJobStatusPollingInterval(10); // seconds
    $client->setApiJobStatusPollingWait(180);     // seconds total wait

    $result = $client->fetchResults($statusUrl)->toArray();
    print_r($result);
} catch (GuzzleException $e) {
    // Handle SharpAPI or network errors
    echo $e->getMessage();
}
```

---

## Context directives

The optional `$context` parameter lets you steer the scoring engine using a formal directive contract. The engine recognises three directive shapes, which can be mixed freely in a single string:

| Directive | Effect |
|-----------|--------|
| `EMPHASIZE: <topic>` | Increases the matching metric weight by one step |
| `DEEMPHASIZE: <topic>` | Decreases the matching metric weight by one step |
| `CREDIT: <skill \| tool \| certification>` | Treats the named item as a plausible role requirement even if it is absent from the job description |

Directives influence the `overall_match` score and the individual metric scores before the weighted average is computed.

**Limit:** the context string may be up to **5000 characters**. Requests exceeding the limit fail with HTTP 422.

Example:

```text
EMPHASIZE: backend scalability
DEEMPHASIZE: frontend frameworks
CREDIT: AWS
CREDIT: Kubernetes
```

---

## Example Response

```json
{
  "data": {
    "type": "api_job_result",
    "id": "5a113c4d-38e9-43e5-80f4-ec3fdea3420e",
    "attributes": {
      "status": "success",
      "type": "hr_resume_job_match_score",
      "result": {
        "match_scores": {
          "overall_match": 88,
          "skills_match": 92,
          "experience_match": 85,
          "education_match": 80,
          "certifications_match": 70,
          "job_title_relevance": 84,
          "industry_experience_match": 75,
          "project_experience_match": 78,
          "technical_stack_match": 90,
          "soft_skills_match": 88,
          "methodologies_match": 82,
          "language_proficiency_match": 95,
          "location_preference_match": 100,
          "remote_work_flexibility": 90,
          "certifications_training_relevance": 70,
          "years_experience_weighting": 80,
          "recent_role_relevance": 83,
          "management_experience_match": 60,
          "cultural_fit_potential": 85,
          "stability_score": 77
        },
        "explanations": {
          "skills_match": "Candidate lists React, Node.js, and JavaScript with strong proficiency.",
          "experience_match": "5+ years experience in a similar role within a tech startup.",
          "education_match": "Bachelor's degree in Computer Science aligns with job requirements.",
          "certifications_match": "Has partial certification coverage (e.g., Scrum Master).",
          "language_proficiency_match": "Fluent in English as required."
        }
      }
    }
  }
}

```

---

### Do you think our API is missing some obvious functionality?

- [Please let us know via GitHub »](https://github.com/sharpapi/php-resume-job-match-score/issues)

---

## Links

Learn more about the [Resume/CV Job Match Score API](https://sharpapi.com/en/catalog/ai/hr-tech/resume-cv-job-match-score) on SharpAPI.com.

Related APIs on SharpAPI.com:

- [Resume/CV Parsing API](https://sharpapi.com/en/catalog/ai/hr-tech/resume-cv-parsing)
- [Job Description Generator API](https://sharpapi.com/en/catalog/ai/hr-tech/job-description-generator)
- [Related Skills Generator API](https://sharpapi.com/en/catalog/ai/hr-tech/related-skills-generator)

SharpAPI is a product of [A2Z WEB PTE. LTD.](https://a2zweb.co/).

---

## Changelog

Please see [CHANGELOG](CHANGELOG.md) for more information on what has changed recently.

---

## Credits

- [A2Z WEB LTD](https://github.com/a2zwebltd)
- [Dawid Makowski](https://github.com/makowskid)
- Boost your [PHP AI](https://sharpapi.com/) capabilities!

---

## License

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE.md)

The MIT License (MIT). Please see [License File](LICENSE.md) for more information.

---
## Social Media

🚀 For the latest news, tutorials, and case studies, don't forget to follow us on:
- [SharpAPI X (formerly Twitter)](https://x.com/SharpAPI)
- [SharpAPI YouTube](https://www.youtube.com/@SharpAPI)
- [SharpAPI Vimeo](https://vimeo.com/SharpAPI)
- [SharpAPI LinkedIn](https://www.linkedin.com/products/a2z-web-ltd-sharpapicom-automate-with-aipowered-api/)
- [SharpAPI Facebook](https://www.facebook.com/profile.php?id=61554115896974)
