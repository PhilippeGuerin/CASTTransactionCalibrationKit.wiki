# Transaction Calibration Kit, v1.9.8
This kit contains basic set of activities which are recommended for the transaction calibration phase. This kit is a starter kit and it is not self-sufficient. The approach is the definition of several rules of grouping, splitting, exclusion, deletion, ignore or overwrite of identification of type or complexity of transaction. 

## What is new in this kit? 
Force the rerun of ignore and delete before apply grouping rules. (SCRAIP-27718) - Update of the grouping procedure in order to filter out any ignore or deleted object as potential grouping element.

## Latest Major update since 1.9.1
* Add installation scripts enhancement in case of the extension is already installed and required creation of custom procedures
* Standard Procedure from the Calibration Kit are calling custom procedures starting the version 1.9.0 of the calibration kit. 
* Custom procedures are by default empty. It will be the responsibility of the consultant in charge of the application to apply the custom which can be specific to the client or specific to the application. 
* Custom procedures are install during the installation of the calibration kit. Also those procedures are dropped during the deletion of the extension via server manager, but those procedures are not touched during an upgrade or a refresh. 

The below custom store procedures are the following:
* custom_tcc_fp_usr_df_delete_rule
* custom_tcc_fp_usr_df_adj_detret_rule
* custom_tcc_fp_usr_df_ignore_rule
* custom_tcc_fp_usr_df_group_rule
* custom_tcc_fp_usr_df_adj_type_rule
* custom_tcc_fp_usr_tf_delete_rule
* custom_tcc_fp_usr_tf_ignore_rule
* custom_tcc_fp_usr_tf_group_rule
* custom_tcc_fp_usr_tf_adj_det_rule
* custom_tcc_fp_usr_tf_adj_type_rule
* custom_tcc_fp_usr_tf_adj_ftr_rule
* custom_tcc_fp_usr_final_rule

## What this extension contains?

### Deletion of some data function:
* Flag as deleted all tables (Oracle, DB2, SQL Server, Sybase, SAP, Seibel,DB400, DDL) as well as Cobol file links which are contain suffix or prefix of error, backup, log… 
* Flag as deleted all DB2 System Tables since they will be view as not maintain by the application team.
* Flag certain table types as deleted since by nature they are for technical purpose.
Adjustment of DET or RET value:
* No specific rules out of the box but the placeholder is ready for your own rules.
Ignore of some data function:
* All objects which have been flagged as missing by the analyzer (unknown objects).
* All tables (Oracle, DB2, SQL Server, Sybase, SAP, Seibel,DB400, DDL) as well as Cobol file links which have less than 3 columns. 
* Flag as ignored all tables (Oracle, DB2, SQL Server, Sybase, SAP, Seibel,DB400, DDL) as well as Cobol file links which are contain suffix or prefix of technical components such as Purge, Dump, Wrk …
* Flag as ignored all tables (Oracle, DB2, SQL Server, Sybase, SAP, Seibel,DB400, DDL) as well as Cobol file links which have only one letter as a name
* Flag as ignored all cobol file links, JCL Data Set, or CICS Data Set if the application contain a DB layer.
Grouping rules of Data function:
* Grouping of all Data Function with a similar name based on the similarity of the name without the suffix after the last _ or -.
* Group all data function with the exact same name. 

### Adjustment of the type of the data function:
* All Cobol File links with an output or report in the name will be view as internal component. 
* All Cobol File links with an input in the name will be view as internal component.
* Force some table as internal or external based on their type. 

### Deletion of transaction function:
* Flag as deleted all transaction with a specific name or extension (error as example).

### Ignore of some transaction function:
* New set of ignore filters for .Net and JEE (error, index, footer, header…).

### Grouping rules of transaction function:
* Grouping of all transactional Function with a similar name based on the similarity of the name without the suffix after the last _ or -.
* Group all data function with the exact same name. 

### Adjustment of DET value on transaction function:
* No specific rules out of the box but the placeholder is ready for your own rules.

### Adjustment of TYPE on transaction function:
* force transaction with a specific pattern (output, search…)  as output. 
* force transaction with a specific pattern (input, update…)  as input. 

### Adjustment of FTR value on transaction function:
* No specific rules out of the box but the placeholder is ready for your own rules. 

### Final set of rules:
* Force FP value as 4 for all SAP transaction and WebDynpro Window without any FTR and DET.
* Clean up all the JCL Jobs or JCL Procedure which are not interacting with Cobol

## In what situation should you install this extension?
This Kit represent an intermediate stage of CAST methodology or technology, not yet in the product, not yet in the official documentation, not yet in the common practices. I do recommend to use systematically to operate CAST technology at best and serve our customers. This Kit has by definition a limited life-time: content of this Kit is supposed to move in standard product, in standard documentation, or in standard practices.

## Transaction Configuration Kit Support versions
Some configuration are available in this extension for:
* CAST AIP 8.1.x
* CAST AIP 8.2.x

## Function Point, Quality and Sizing support

This extension provides the following support:
   * Function Points (transactions): a green tick indicates that OMG Function Point counting and Transaction Risk Index are supported
   * Quality and Sizing: a green tick indicates that CAST can measure size and that a minimum set of Quality Rules exist

## CAST AIP compatibility

### This extension is compatible with:
CAST AIP >8.1.x to CAST AIP 8.2.x

### Supported DBMS servers
Only on CSS 

## Bug Fix List
* None so far

## Download and installation instructions

Please see:  [Extension Link Installation](http://doc.castsoftware.com/display/DOCEXT/Extension+download+and+installation)
