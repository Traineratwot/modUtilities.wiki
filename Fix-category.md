после обновления до версий >= 2.8.4
возможны проблемы с REST, это связано с тем что я решил хранить категории не по ID а по имени,
а также на всякий случай расширил поле url до 100 символов
# ИСПРАВЛЕНИЕ:
не забудьте поменять `префикс` на свой

SQL
```sql
ALTER TABLE `{$prefix}utilrest`
	DROP INDEX `FK_modutil_utilrest_modutil_utilrestcategory`,
	DROP FOREIGN KEY `FK_modutil_utilrest_modutil_utilrestcategory`;
ALTER TABLE `{$prefix}utilrest`
	CHANGE COLUMN `url` `url` VARCHAR(100) NULL DEFAULT NULL AFTER `permission`,
	CHANGE COLUMN `category` `category` VARCHAR(50) NULL DEFAULT NULL AFTER `BASIC_auth`;
```

PHP
```php
$modx->addPackage('modutilities', MODX_CORE_PATH . 'components/modutilities/model/');
$Utilrests = $modx->getIterator('Utilrest');
/** @var Utilrest $rs */
foreach ($Utilrests as $rs) {
	$cat = $rs->get('category');
		if (is_numeric($cat)) {
			$cat_ = $modx->getObject('Utilrestcategory', $cat);
			$rs->set('category', $cat_->get('name'));
			$rs->save();
		}
	}
```