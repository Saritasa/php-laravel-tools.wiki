Form request is user's API request that can validate attributes details before they comes to Controller.

Generated FormRequest for model will contain same attributes as model has. This attributes will be validated  with basic validation rules that we can get from database table structure, such as type, max length and foreign key constraints:

```php
'user_id' => 'required|exists:users,id|integer',
'status_id' => 'nullable|exists:bid_statuses,id|integer',
'proposed_start_date' => 'required|date',
'days_count' => 'required|integer',
'proposal_attachment' => 'nullable|string|max:255',
```

## Generation

Just type following artisan command:

```bash
$ php artisan make:form_request ModelName FormRequestName
```

It allows to generate FormRequest class with rules based on model's attributes.

There are two generated sets:
+ Properties docblock with type, name and description (from column comment)
+ Form request rules

## Form request attributes names

Attributes names format is configurable via `models.suggest_attribute_names_constants` config (:gear:)
and can be formatted as follows:

+ Simple string: **'role_id'**
+ Model attribute constant name: **User::ROLE_ID**

> :information_source: See [[constants advantages|Advantages-of-constants-with-attribute-names]] with explanation why we ~~should~~ can use constants with attribute names

## Validation rules dictionaries

There are two validation rule dictionary that can be configured in `rules.dictionary` (:gear:) config:

+ **StringValidationRulesDictionary** that builds string rules: 'required|integer'
+ [**FluentValidationRulesDictionary**](https://github.com/Saritasa/php-laravel-fluent-validation) that builds object rules: Rule::required()->int()

## Examples
'String' example, where attributes names and rules is a just string:
```php
<?php

namespace App\Http\Requests;

/**
* BidRequest form request.
*
* @property-read integer $user_id User who created bid
* @property-read integer $contractor_id Contractor ID
* @property-read integer $job_id Job ID
* @property-read integer|null $status_id
* @property-read integer|null $accepted_by Manager who accepted bid
* @property-read integer|null $pre_approved_by
* @property-read string $proposed_start_date Estimated Start date
* @property-read integer $days_count Estimated  End date
* @property-read string $proposed_end_date Estimated Start date
* @property-read float $proposed_cost Estimated cost
* @property-read string|null $note
* @property-read string|null $proposal_attachment Attached proposal
* @property-read string|null $proposal_uploaded_at Proposal uploaded date
* @property-read string $url_token
*/
class BidRequest extends \Illuminate\Foundation\Http\FormRequest
{
    /**
    * Rules that should be applied to validate request.
    *
    * @return array
    */
    public function rules(): array
    {
        return [
            'user_id' => 'required|exists:users,id|integer',
            'contractor_id' => 'required|exists:contractors,id|integer',
            'job_id' => 'required|exists:jobs,id|integer',
            'status_id' => 'nullable|exists:bid_statuses,id|integer',
            'accepted_by' => 'nullable|exists:users,id|integer',
            'pre_approved_by' => 'nullable|exists:users,id|integer',
            'proposed_start_date' => 'required|date',
            'days_count' => 'required|integer',
            'proposed_end_date' => 'required|date',
            'proposed_cost' => 'required|numeric',
            'note' => 'nullable|string|max:65535',
            'proposal_attachment' => 'nullable|string|max:255',
            'proposal_uploaded_at' => 'nullable|date',
            'url_token' => 'required|string|max:191'
        ];
    }
}

```

OOP example, where attribute names is a model constants and rules is [fluent validation](https://github.com/Saritasa/php-laravel-fluent-validation) object:

```php
<?php

namespace App\Http\Requests;

use Illuminate\Foundation\Http\FormRequest;
use App\Models\Bid;
use Saritasa\Laravel\Validation\Rule;

/**
* BidRequest form request.
*
* @property-read integer $user_id User who created bid
* @property-read integer $contractor_id Contractor ID
* @property-read integer $job_id Job ID
* @property-read integer|null $status_id
* @property-read integer|null $accepted_by Manager who accepted bid
* @property-read integer|null $pre_approved_by
* @property-read string $proposed_start_date Estimated Start date
* @property-read integer $days_count Estimated  End date
* @property-read string $proposed_end_date Estimated Start date
* @property-read float $proposed_cost Estimated cost
* @property-read string|null $note
* @property-read string|null $proposal_attachment Attached proposal
* @property-read string|null $proposal_uploaded_at Proposal uploaded date
* @property-read string $url_token
*/
class BidRequest extends FormRequest
{
    /**
    * Rules that should be applied to validate request.
    *
    * @return array
    */
    public function rules(): array
    {
        return [
            Bid::USER_ID => Rule::required()->exists('users','id')->int(),
            Bid::CONTRACTOR_ID => Rule::required()->exists('contractors','id')->int(),
            Bid::JOB_ID => Rule::required()->exists('jobs','id')->int(),
            Bid::STATUS_ID => Rule::nullable()->exists('bid_statuses','id')->int(),
            Bid::ACCEPTED_BY => Rule::nullable()->exists('users','id')->int(),
            Bid::PRE_APPROVED_BY => Rule::nullable()->exists('users','id')->int(),
            Bid::PROPOSED_START_DATE => Rule::required()->date(),
            Bid::DAYS_COUNT => Rule::required()->int(),
            Bid::PROPOSED_END_DATE => Rule::required()->date(),
            Bid::PROPOSED_COST => Rule::required()->numeric(),
            Bid::NOTE => Rule::nullable()->string()->max(65535),
            Bid::PROPOSAL_ATTACHMENT => Rule::nullable()->string()->max(255),
            Bid::PROPOSAL_UPLOADED_AT => Rule::nullable()->date(),
            Bid::URL_TOKEN => Rule::required()->string()->max(191)
        ];
    }
}

```

***

## Next step

Request can have attributes and to simplify passing this attributes from one application layer o another [[we can use DTO >>>|DTO]]