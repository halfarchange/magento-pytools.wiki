Welcome to the magento-pytools wiki!

'''php
/**
 * Class similar to the basics of Drupal views that can retrieve selected fields from nodes but much faster
 *
 * Examples of usage :
 * $fastsql = new fast_views_sql();
 * $mycases = $fastsql->getRecords('case', 'DONSET, YRONSET, NAME, DOSES1, DOSES2, DOSES', "WHERE [EPID] LIKE 'KP/60/%' AND [SPECFROM] = 1" );
 * $mycases = $fastsql->getRecords('case', 'DONSET, YRONSET, NAME, DOSES1, DOSES2, DOSES', "FT/64/13/080 ,KP/60/17/001, KP/60/17/003" );
 * $mycases = $fastsql->getRecords('case', 'DONSET, YRONSET, NAME, DOSES1, DOSES2, DOSES', array(111, 112, 113) ); # nids
 * $mycases = $fastsql->getRecords('case', array( array('name' => 'field_doses1', 'delta' => 0), array('name' => 'field_doses2', 'delta' => 0)', array('name' => 'field_doses', 'delta' => 0) ), "FT/64/13/080 ,KP/60/17/001, KP/60/17/003" );
 * foreach($mycases->records as &$c) $c['DOSES1'] += 2;
 * $fastsql->reCompute($c, 'DOSES');
 * $fastsql->update($mycases, 'DOSES');
 *
 * update can work on any cardinality for any field STARTING with "field_" (user created fields), this should not be used on other internal fields (such as geography)
 * 
 * To get only the SQL, simply add SQL to the getRecords method name :
 * $sql = $fastsql->getRecordsSQL('case', 'DONSET, YRONSET, NAME, DOSES1, DOSES2, DOSES', "WHERE [EPID] LIKE 'KP/60/%' AND [SPECFROM] = 1" );
 *
 * Please note however that in this case if the request had to be cut in several SQL request (such as > 61 joins or several group bys...), this wont be done
 * this does not happen with getRecords that automatically cut and batch the SQL to retrieve a record with more than NB_JOIN_MAX fields requested
 */
'''