## Model-based DTO class

[DTO](https://en.wikipedia.org/wiki/Data_transfer_object) is an object created to transfer model details between application layers. For example from Form Request to business-logic layer via Controller. 

Generated DTO for each model will extend [DTO class](https://github.com/Saritasa/php-common#dto) from Saritasa's package.

Generated DTO class will contain same attributes as model has, so, when you receives some DTO object, you can easy access DTO attribute or event fill your model data from DTO:

```php
$userDto->first_name;
$userModel->fill($userDto->toArray())
```

## Generating

To generate new DTO for model just run Artisan console command:

```bash
$ php artisan make:dto ModelName DtoName
```

This command accepts few parameters:

+ `ModelName` - the name of the model that should be used as a prototype (required)
+ `DtoName` - the name of DTO class that should be generated (optional)
+ `--I|immutable` - should new DTO be immutable or not. Config value used when not passed
+ `--S|strict` - should new DTO be strict typed or not. Config value used when not passed
+ `--C|constants` - need add constants with attributes names or not. Config value used when not passed

> :information_source: See [[constants advantages|Advantages-of-constants-with-attribute-names]] with explanation why we ~~should~~ can use constants with attribute names

This command allows to generate DTO class with properties based on model's attributes.

There are three generated sets:
+ Properties docblock with type, name and description (from column comment) for protected variables
+ DTO class properties with public or protected visibility
+ DTO constants with properties names

## Examples

General DTO (with public properties):

```php
<?php

namespace App\Models\Dto;

use Saritasa\Dto;

/**
 * GeneralCategoryData DTO.
 */
class GeneralCategoryData extends Dto
{
    const ID = 'id';
    const NAME = 'name';
    const ICON = 'icon';

    /**
     * .
     *
     * @var integer
     */
    public $id;

    /**
     * Category name: electrical, plumbing etc..
     *
     * @var string
     */
    public $name;

    /**
     * Category thumbnail.
     *
     * @var string|null
     */
    public $icon;
}

```

Immutable DTO (with protected properties):

```php
<?php

namespace App\Models\Dto;

use Saritasa\Dto;

/**
 * ImmutableCategoryData DTO.
 *
 * @property-read integer $id
 * @property-read string $name Category name: electrical, plumbing etc.
 * @property-read string|null $icon Category thumbnail
 */
class ImmutableCategoryData extends Dto
{
    const ID = 'id';
    const NAME = 'name';
    const ICON = 'icon';

    /**
     * .
     *
     * @var integer
     */
    protected $id;

    /**
     * Category name: electrical, plumbing etc..
     *
     * @var string
     */
    protected $name;

    /**
     * Category thumbnail.
     *
     * @var string|null
     */
    protected $icon;
}

```

Strict-typed DTO (with typehinted getters and setters and protected properties as a result):

```php
<?php

namespace App\Models\Dto;

use Saritasa\Dto;

/**
 * StrictTypedCategoryData DTO.
 *
 * @property integer $id
 * @property string $name Category name: electrical, plumbing etc.
 * @property string|null $icon Category thumbnail
 */
class StrictTypedCategoryData extends Dto
{
    const ID = 'id';
    const NAME = 'name';
    const ICON = 'icon';

    /**
     * .
     *
     * @var integer
     */
    protected $id;

    /**
     * Category name: electrical, plumbing etc..
     *
     * @var string
     */
    protected $name;

    /**
     * Category thumbnail.
     *
     * @var string|null
     */
    protected $icon;

    /**
     * Get id attribute value.
     *
     * @return integer
     */
    public function getId(): int
    {
        return $this->id;
    }

    /**
     * Get name attribute value.
     *
     * @return string
     */
    public function getName(): string
    {
        return $this->name;
    }

    /**
     * Get icon attribute value.
     *
     * @return string|null
     */
    public function getIcon(): ?string
    {
        return $this->icon;
    }

    /**
     * Set id attribute value.
     *
     * @param integer $id New attribute value
     *
     * @return void
     */
    public function setId(int $id): void
    {
        $this->id = $id;
    }

    /**
     * Set name attribute value.
     *
     * @param string $name New attribute value
     *
     * @return void
     */
    public function setName(string $name): void
    {
        $this->name = $name;
    }

    /**
     * Set icon attribute value.
     *
     * @param string|null $icon New attribute value
     *
     * @return void
     */
    public function setIcon(?string $icon): void
    {
        $this->icon = $icon;
    }
}


```

Immutable strict typed DTO (typehinted getters and setters and as a result protected properties. Setters are also protected):

```php
<?php

namespace App\Models\Dto;

use Saritasa\Dto;

/**
 * StrictTypedImmutableCategoryData DTO.
 *
 * @property-read integer $id
 * @property-read string $name Category name: electrical, plumbing etc.
 * @property-read string|null $icon Category thumbnail
 */
class StrictTypedImmutableCategoryData extends Dto
{
    const ID = 'id';
    const NAME = 'name';
    const ICON = 'icon';

    /**
     * .
     *
     * @var integer
     */
    protected $id;

    /**
     * Category name: electrical, plumbing etc..
     *
     * @var string
     */
    protected $name;

    /**
     * Category thumbnail.
     *
     * @var string|null
     */
    protected $icon;

    /**
     * Get id attribute value.
     *
     * @return integer
     */
    public function getId(): int
    {
        return $this->id;
    }

    /**
     * Get name attribute value.
     *
     * @return string
     */
    public function getName(): string
    {
        return $this->name;
    }

    /**
     * Get icon attribute value.
     *
     * @return string|null
     */
    public function getIcon(): ?string
    {
        return $this->icon;
    }

    /**
     * Set id attribute value.
     *
     * @param integer $id New attribute value
     *
     * @return void
     */
    protected function setId(int $id): void
    {
        $this->id = $id;
    }

    /**
     * Set name attribute value.
     *
     * @param string $name New attribute value
     *
     * @return void
     */
    protected function setName(string $name): void
    {
        $this->name = $name;
    }

    /**
     * Set icon attribute value.
     *
     * @param string|null $icon New attribute value
     *
     * @return void
     */
    protected function setIcon(?string $icon): void
    {
        $this->icon = $icon;
    }
}

```
