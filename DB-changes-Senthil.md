#18-July-2015

##Create Schema
```
CREATE DATABASE IF NOT EXISTS d2d;
USE d2d;

--
-- Definition of table `catalog_master`
--

DROP TABLE IF EXISTS `catalog_master`;
CREATE TABLE `catalog_master` (
  `id` int(10) unsigned NOT NULL AUTO_INCREMENT,
  `name` varchar(45) DEFAULT NULL,
  `description` varchar(100) DEFAULT NULL,
  `created_on` datetime DEFAULT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=2 DEFAULT CHARSET=latin1;

--
-- Dumping data for table `catalog_master`
--

/*!40000 ALTER TABLE `catalog_master` DISABLE KEYS */;
INSERT INTO `catalog_master` VALUES  (1,'Size','size','2015-07-18 12:25:41');
/*!40000 ALTER TABLE `catalog_master` ENABLE KEYS */;


--
-- Definition of table `catalog_value`
--

DROP TABLE IF EXISTS `catalog_value`;
CREATE TABLE `catalog_value` (
  `id` int(10) unsigned NOT NULL AUTO_INCREMENT,
  `catalog_value` varchar(90) DEFAULT NULL,
  `catalogmaster_id` int(10) unsigned DEFAULT NULL,
  `catalogvalue_id` int(10) unsigned DEFAULT NULL,
  `created_on` datetime DEFAULT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=6 DEFAULT CHARSET=latin1;

--
-- Dumping data for table `catalog_value`
--

/*!40000 ALTER TABLE `catalog_value` DISABLE KEYS */;
INSERT INTO `catalog_value` VALUES  (2,'s1',1,NULL,'2015-07-18 13:20:43'),
 (3,'s2',1,NULL,'2015-07-18 13:20:43'),
 (4,'s3',1,NULL,'2015-07-18 13:20:43'),
 (5,'s4',1,NULL,'2015-07-18 13:20:43');
/*!40000 ALTER TABLE `catalog_value` ENABLE KEYS */;


--
-- Definition of table `d_accessories`
--

DROP TABLE IF EXISTS `d_accessories`;
CREATE TABLE `d_accessories` (
  `id` int(10) unsigned NOT NULL AUTO_INCREMENT,
  `name` varchar(45) DEFAULT NULL,
  `order_id` int(10) unsigned DEFAULT NULL,
  `description` text,
  `quantity` int(10) unsigned DEFAULT NULL,
  `rate_each` double DEFAULT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=latin1;

--
-- Dumping data for table `d_accessories`
--

/*!40000 ALTER TABLE `d_accessories` DISABLE KEYS */;
/*!40000 ALTER TABLE `d_accessories` ENABLE KEYS */;


--
-- Definition of table `d_fabric`
--

DROP TABLE IF EXISTS `d_fabric`;
CREATE TABLE `d_fabric` (
  `id` int(10) unsigned NOT NULL AUTO_INCREMENT,
  `name` varchar(45) DEFAULT NULL,
  `process_type` int(10) unsigned DEFAULT NULL,
  `final_gsm` double DEFAULT NULL,
  `measurement` int(10) unsigned DEFAULT NULL,
  `order_id` int(10) unsigned DEFAULT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=latin1;

--
-- Dumping data for table `d_fabric`
--

/*!40000 ALTER TABLE `d_fabric` DISABLE KEYS */;
/*!40000 ALTER TABLE `d_fabric` ENABLE KEYS */;


--
-- Definition of table `d_fabricsize`
--

DROP TABLE IF EXISTS `d_fabricsize`;
CREATE TABLE `d_fabricsize` (
  `id` int(10) unsigned NOT NULL AUTO_INCREMENT,
  `size` int(10) unsigned DEFAULT NULL,
  `color` int(10) unsigned DEFAULT NULL,
  `pieces` int(10) unsigned DEFAULT NULL,
  `created_by` int(10) unsigned DEFAULT NULL,
  `created_on` datetime DEFAULT NULL,
  `modified_by` int(10) unsigned DEFAULT NULL,
  `modified_on` datetime DEFAULT NULL,
  `order_id` int(10) unsigned DEFAULT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=latin1;

--
-- Dumping data for table `d_fabricsize`
--

/*!40000 ALTER TABLE `d_fabricsize` DISABLE KEYS */;
/*!40000 ALTER TABLE `d_fabricsize` ENABLE KEYS */;


--
-- Definition of table `d_order`
--

DROP TABLE IF EXISTS `d_order`;
CREATE TABLE `d_order` (
  `id` int(10) unsigned NOT NULL AUTO_INCREMENT,
  `name` varchar(100) NOT NULL,
  `season` varchar(45) DEFAULT NULL,
  `merchandiser` int(10) unsigned DEFAULT NULL,
  `quantity` int(10) unsigned DEFAULT NULL,
  `gsm` int(10) unsigned DEFAULT NULL,
  `excess_percent` int(10) unsigned DEFAULT NULL,
  `delivery_date` datetime DEFAULT NULL,
  `order_date` datetime DEFAULT NULL,
  `delivery_type` int(10) unsigned DEFAULT NULL,
  `created_on` datetime DEFAULT NULL,
  `created_by` int(10) unsigned DEFAULT NULL,
  `modified_on` datetime DEFAULT NULL,
  `modified_by` int(10) unsigned DEFAULT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=latin1;
```