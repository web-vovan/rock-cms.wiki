Данное поле позволит прикрепить к ресурсу несколько изображений.

Код модели

```
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Spatie\MediaLibrary\HasMedia;
use Spatie\MediaLibrary\InteractsWithMedia;

class Post extends Model implements HasMedia
{
    use InteractsWithMedia;

    public function registerMediaCollections(): void
    {
        $this->addMediaCollection('preview');
    }
}
```

Код livewire компонента

```
<?php

namespace App\Http\Livewire\Admin\Posts;

use App\Models\Post;
use Livewire\WithFileUploads;
use WebVovan\RockCms\Http\Livewire\ResourceComponent;
use WebVovan\RockCms\Traits\Livewire\HasMedia;

class PostItem extends ResourceComponent
{
    use WithFileUploads;
    use HasMedia;

    public Post $resource;

    public string $resourceClass = Post::class;
    public string $nameRouteResourceList = 'posts.list';
    public string $nameRouteResourceEdit = 'posts.edit';

    // свойство для изображений
    public $images;

    protected $rules = [
        'resource.title' => 'string|required',
        'resource.desc' => 'string',
        'images' => 'nullable'
    ];

    public function init()
    {
        $this->resource->title = $this->resource->title ?? '';
        $this->resource->desc = $this->resource->desc ?? '';

        // инициализация свойства с изображением
        $this->images = $this->resource->getMedia('images')->toArray() ?? [];
    }

    public function save()
    {
        $this->resource->save();

        // сохранение изображений
        $this->saveCollectionMedia($this->resource, $this->images, 'images');
    }

    public function render()
    {
        return view('livewire.admin.posts.post-item');
    }
}
```

Вызов свойства в шаблоне

```
<x-rock-cms::collection-image :model="$images" field="images" title="Картинки"/>
```