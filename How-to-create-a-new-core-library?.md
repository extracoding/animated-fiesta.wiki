### Follow the steps to create a new core library in the plugin

1. Create a new file e.g. `video.php` in the `includes` directory
2. Open the newly created file and name it same as class name `Class Video {`
3. You can use this code snippet as a template

namespace vFlix\Includes;

if ( ! defined( 'ABSPATH' ) ) {
    exit('restricted access');
}

use \vFlix\Includes\Enqueue_Scripts;

class CLASS_NAME_SAME_AS_FILE_NAME {
    /**
     * Class constructor method
     *
     * @since 1.0.0
     * @return void
     */
    public function __construct() {}
}

