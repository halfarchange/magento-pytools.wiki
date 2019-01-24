Welcome to the magento-pytools wiki!

```php
class fast_views_sql {
  const NB_JOIN_MAX = 50;              // maximum number of variables to join to avoid >61 which is a mysql limit
  const MAX_EXECUTION_TIME = 1800;     // 30 minutes for big scripts, might need to be increased in the future for millions of rows
  const WAIT_PERCENTAGE = 2.5;         // number of seconds before new % done displayed during verbose output
  const UPDATE_ALL_NIDS_CHUNK = 10000; // maximum number of nids IN ( x,y,z ) to avoid mysql has gone away on request too long
  /* SQL parts used to generate the SQL requests */
  const SQL_PART_BASE = "node_%s.%s_value";
  const SQL_PART_COL  = "node_%s.%s_value as %s";
  const SQL_PART_JOIN = "LEFT JOIN field_data_%s node_%s ON node_%s.entity_id = node.nid AND node_%s.entity_type = 'node' AND node_%s.delta = %d";
  const SQL_UPDATE_DATA = "UPDATE field_data_%s f INNER JOIN node n on f.entity_id = n.nid and f.revision_id = n.vid SET f.%s_value = %s where f.delta = %d and f.bundle = '%s' and f.language = '". LANGUAGE_NONE ."' and deleted = 0 and entity_id IN ( %s );";
  const SQL_UPDATE_FLAT_DATA = "UPDATE {flat_%s} f SET f.%s = %s where f.nid IN ( %s );";

  // Only for Pakistan
  const GEO_LEVELS_LABEL = array('COUNTRY' => 1, 'PROVINCE' => 2, 'DISTRICT' => 3, 'TEHSIL' => 4, 'UC' => 5); 
  const GEO_LEVELS_CODE  = array('CCODE' => 1, 'PCODE' => 2, 'DCODE' => 3, 'TCODE' => 4, 'UCCODE' => 5, 'UCODE' => 5);
  private $drupal_area_offset = 0;  // PAK stays at 0, AFG is +1 for areas (except country as country is not an area)
  
  // these are kind of constants either literal or generated during constructor once (could be singletoned)
  public  $SQL_JOIN_REVERSE;
  public  $SQL_TEMPLATE;
  private $USE_FLAT_TABLE = True;
  public  $LANGUAGE = 'und';    // as of 2019 no language translation is used in Drupal in the nodes therefore only 'und' is used
  private $stdout_mode = 1;     // 1 = buffered drupal, 2 = synchronous normal web page outside Drupal, 3 = synchronous shell script
  public  $VERBOSE_DISPLAY = 0; // -1 = dont display anything (for crontab), 0 = No verbose, 1 = statistics only, 2 = stats + SQL used for debugguing
  public  $stats = array();     // collection of different moment during the execution
  public  $percent_time = 0;    // time at construct of the class to be used to filter percentage display

  private $should_clear_cache = false;  // to detect if the clearcache has been called or some updates have been performed but no clear cache detected at the end of the script
  private $all_errors = array();        // a cache of all errors happened during the script to be displayed at the end
  private $current_computed_field = ''; // to know which computed field is currently being executed to catch error
}
```