```
-- Executed on a component level that has a web-interface

-- Each web service in a system contains a set of validators.
-- Example 1: INSERT INTO `web_service` ( `name` ) VALUES ( 'ex01_restful_web-service' );
INSERT INTO `web_service` ( `name` ) VALUES ( '<WEB_SERVICE_NAME>' );

-- Each validator is responsible of validating a set of fields in models that belong to a certain controller.
-- insert a record for each validator
-- Example 2: INSERT INTO `validator` ( `name` ) VALUES ( 'CustomerValidator' );
INSERT INTO `validator` ( `name`, `web_service_id` )
    VALUES ( '<DB_ENTITY_NAME>Validator', (SELECT `id` FROM `web_service` WHERE `name` = 'ex01_restful_web-service') );

-- insert 2 records for each field that might be a textual_validation_rule or a numeric_validation_rule in 2 tables as those combinations:
--   ( validation_rule and textual_validation_rule ) OR ( validation_rule and numeric_validation_rule )
-- Example 3:
-- INSERT INTO `validation_rule` ( `field_name`, `validation_message`, `validator_id` )
--    VALUES ( 'name', 'Name contains invalid characters which shall contain letters with minimum of 5 characters and maximum of 250 characters.',
--             (SELECT `id` FROM `validator` WHERE `name` = 'CustomerValidator') );
-- Example 4:
-- INSERT INTO `validation_rule` ( `field_name`, `validation_message`, `validator_id` )
--    VALUES ( 'balance', 'Initial balance should be 1,000.0 �', (SELECT `id` FROM `validator` WHERE `name` = 'CustomerValidator') );
INSERT INTO `validation_rule` ( `field_name`, `validation_message`, `validator_id` )
    VALUES ( '<FIELD_NAME>', '<VALIDATION_MESSAGE>', (SELECT `id` FROM `validator` WHERE `name` = '<DB_ENTITY_NAME>Validator') );

-- Remaining recrod of example 3:
-- INSERT INTO `textual_validation_rule` ( `textual_validation_rule_id`, `required_message`, `validation_regex_pattern` )
--    VALUES ( (SELECT `id` FROM `validation_rule` WHERE `field_name` = 'name' ), 'Name is required.', '[a-zA-Z\ ]{5,250}' );
INSERT INTO `textual_validation_rule` ( `textual_validation_rule_id`, `required_message`, `validation_regex_pattern` )
    VALUES ( (SELECT `id` FROM `validation_rule` WHERE `field_name` = '<FIELD_NAME>' ), '<REQUIRED_MESSAGE>', '<VALIDATION_REGEX_PATTERN>' );

-- Remaining recrod of example 4:
-- INSERT INTO `numeric_validation_rule` ( `numeric_validation_rule_id`, `validation_comparison_operator`, `validation_threshold_value` )
--    VALUES ( (SELECT `id` FROM `validation_rule` WHERE `field_name` = 'balance' ), '!=', 1000 );
INSERT INTO `numeric_validation_rule` ( `numeric_validation_rule_id`, `validation_comparison_operator`, `validation_threshold_value` )
    VALUES ( (SELECT `id` FROM `validation_rule` WHERE `field_name` = '<FIELD_NAME>' ), '<VALIDATION_COMPARISON_OPERATOR>', <VALIDATION_THRESHOLD_VALUE> );
```
