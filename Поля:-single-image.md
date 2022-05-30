Данное поле позволить прикрепить к ресурсу одно изображение.

Для прикрепления изображения используется библиотека laravel-medialibrary от spatie.

Для правильной работы необходимо внести правки в модель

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
        $this->addMediaCollection('preview')
            ->singleFile();
    }
}
```

В livewire компоненте ресурса нужно добавить публичное свойство с тем именем, что и имя коллекции из модели.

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

    // свойство для изображения
    public $preview;
    
    protected $rules = [
        'resource.title' => 'string|required',
        'resource.desc' => 'string',
        'preview' => 'nullable'
    ];

    public function init()
    {
        $this->resource->title = $this->resource->title ?? '';
        $this->resource->desc = $this->resource->desc ?? '';

        // инициализация свойства с изображением
        $this->preview = $this->resource->getFirstMedia('preview') ?? null;
    }

    public function save()
    {
        $this->resource->save();

        // сохранение изображения
        $this->saveSingleMedia($this->resource, $this->preview, 'preview');
    }

    public function render()
    {
        return view('livewire.admin.posts.post-item');
    }
}
```

В шаблоне поле с изображением вызывается так

```
<x-rock-cms::single-image :model="$preview" field="preview" title="Превью"/>
```