`
    <?php

    $dir = './src';

    recurseDir($dir);

    function recurseDir($dir) {

        if (!in_array($dir, array('.', '..'))) {

            if (!is_dir($dir)) {
                if (strpos($dir, '.c') !== false) {
                    handleMethod($dir);
                }
            } else {
                $dh = opendir($dir);
                while(($file = readdir($dh)) !== false) {
                    if (!in_array($file, array('.', '..'))) {
                        recurseDir($dir . '/' . $file);
                    }
                }
            }
        }
    }

    function handleMethod($file) {
        $content = file_get_contents($file);
        $preg = "/([^ (](ngx_.*?)\(.*?\n*.*?\)\s*{)/";
        preg_match_all($preg, $content, $matchall);
        $replacement = '${1}
        printf("${2}\n");';
        $newContent = preg_replace($preg, $replacement, $content);                                               
        file_put_contents($file, $newContent);                                                                   
    }                                                                                                            
                                                                                                                 
    ?>  
`
其实就是在函数的第一行打印函数名字，然后重新编译nginx