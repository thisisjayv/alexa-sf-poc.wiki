@isTest
public with sharing class QARTriggerHandler_Test {
   
 
    static testMethod void validateQAFEndDate() {

    QAF_Fee_Rate__c objFeeEmptyEnd = new QAF_Fee_Rate__c( Start_Date__c=System.today() , Type__c = 'SNF', X100k_and_more_Bed_Days_Rate__c=23, Normal_Bed_days_Rate__c=22);
    insert objFeeEmptyEnd;
     
    Test.startTest();
    QAF_Fee_Rate__c objFee = new QAF_Fee_Rate__c( Start_Date__c=System.today() , End_Date__c = System.today() + 5, Type__c = 'SNF', X100k_and_more_Bed_Days_Rate__c=23, Normal_Bed_days_Rate__c=22);
    try{
        insert objFee;
    }
    catch(exception e){
        system.debug(e);
    }
   
    Test.stopTest();

    }


    static testMethod void validateQAFEndDateEmpty() {

        QAF_Fee_Rate__c objFeeEmptyEnd = new QAF_Fee_Rate__c( Start_Date__c=System.today() ,End_Date__c = System.today() + 5, Type__c = 'SNF', X100k_and_more_Bed_Days_Rate__c=23, Normal_Bed_days_Rate__c=22);
        insert objFeeEmptyEnd;
         
        Test.startTest();
        QAF_Fee_Rate__c objFee1 = new QAF_Fee_Rate__c( Start_Date__c=System.today() , Type__c = 'SNF', X100k_and_more_Bed_Days_Rate__c=23, Normal_Bed_days_Rate__c=22);
        QAF_Fee_Rate__c objFee2 = new QAF_Fee_Rate__c( Start_Date__c=System.today()+6 , Type__c = 'SNF', X100k_and_more_Bed_Days_Rate__c=23, Normal_Bed_days_Rate__c=22);
        list<QAF_Fee_Rate__c> lstObjfee = new List<QAF_Fee_Rate__c>();
        lstObjfee.add(objFee1);
        lstObjfee.add(objFee2);
        try{
            insert lstObjfee;
        }
        catch(exception e){
            system.debug(e);
        }
       
        Test.stopTest();
    
        }

        static testMethod void validateQAFEndDateEmptyandCjec() {

            QAF_Fee_Rate__c objFeeEmptyEnd = new QAF_Fee_Rate__c( Start_Date__c=System.today() ,End_Date__c = System.today() + 5, Type__c = 'SNF', X100k_and_more_Bed_Days_Rate__c=23, Normal_Bed_days_Rate__c=22);
            insert objFeeEmptyEnd;
            QAF_Fee_Rate__c objFeeEmptyEnd2 = new QAF_Fee_Rate__c( Start_Date__c=System.today()+6 ,End_Date__c = System.today() + 11, Type__c = 'SNF', X100k_and_more_Bed_Days_Rate__c=23, Normal_Bed_days_Rate__c=22);
            insert objFeeEmptyEnd2;
             
            Test.startTest();
            QAF_Fee_Rate__c objFee1 = new QAF_Fee_Rate__c( Start_Date__c=System.today() , Type__c = 'SNF', X100k_and_more_Bed_Days_Rate__c=23, Normal_Bed_days_Rate__c=22);
            QAF_Fee_Rate__c objFee2 = new QAF_Fee_Rate__c( Start_Date__c=System.today()+6 , Type__c = 'SNF', X100k_and_more_Bed_Days_Rate__c=23, Normal_Bed_days_Rate__c=22);
            list<QAF_Fee_Rate__c> lstObjfee = new List<QAF_Fee_Rate__c>();
            lstObjfee.add(objFee1);
            lstObjfee.add(objFee2);
            try{
                insert lstObjfee;
            }
            catch(exception e){
                system.debug(e);
            }
           
            Test.stopTest();
        
            }


            static testMethod void validateStartEnd1() {

                QAF_Fee_Rate__c objFeeEmptyEnd = new QAF_Fee_Rate__c( Start_Date__c=System.today() ,End_Date__c = System.today() + 5, Type__c = 'SNF', X100k_and_more_Bed_Days_Rate__c=23, Normal_Bed_days_Rate__c=22);
                insert objFeeEmptyEnd;
                QAF_Fee_Rate__c objFeeEmptyEnd2 = new QAF_Fee_Rate__c( Start_Date__c=System.today()+6 ,End_Date__c = System.today() + 11, Type__c = 'SNF', X100k_and_more_Bed_Days_Rate__c=23, Normal_Bed_days_Rate__c=22);
                insert objFeeEmptyEnd2;
                 
                Test.startTest();
                QAF_Fee_Rate__c objFee1 = new QAF_Fee_Rate__c( Start_Date__c=System.today()+1 ,End_Date__c = System.today() + 5, Type__c = 'SNF', X100k_and_more_Bed_Days_Rate__c=23, Normal_Bed_days_Rate__c=22);
                QAF_Fee_Rate__c objFee2 = new QAF_Fee_Rate__c( Start_Date__c=System.today()+7 ,End_Date__c = System.today() + 11, Type__c = 'SNF', X100k_and_more_Bed_Days_Rate__c=23, Normal_Bed_days_Rate__c=22);
                list<QAF_Fee_Rate__c> lstObjfee = new List<QAF_Fee_Rate__c>();
                lstObjfee.add(objFee1);
                lstObjfee.add(objFee2);
                try{
                    insert lstObjfee;
                }
                catch(exception e){
                    system.debug(e);
                }
               
                Test.stopTest();
            
                }


                static testMethod void validateStartEnd2() {

                    QAF_Fee_Rate__c objFeeEmptyEnd = new QAF_Fee_Rate__c( Start_Date__c=System.today() ,End_Date__c = System.today() + 5, Type__c = 'SNF', X100k_and_more_Bed_Days_Rate__c=23, Normal_Bed_days_Rate__c=22);
                    insert objFeeEmptyEnd;
                    QAF_Fee_Rate__c objFeeEmptyEnd2 = new QAF_Fee_Rate__c( Start_Date__c=System.today()+6 ,End_Date__c = System.today() + 11, Type__c = 'SNF', X100k_and_more_Bed_Days_Rate__c=23, Normal_Bed_days_Rate__c=22);
                    insert objFeeEmptyEnd2;
                     
                    Test.startTest();
                    QAF_Fee_Rate__c objFee1 = new QAF_Fee_Rate__c( Start_Date__c=System.today()-1 ,End_Date__c = System.today()+4, Type__c = 'SNF', X100k_and_more_Bed_Days_Rate__c=23, Normal_Bed_days_Rate__c=22);
                    QAF_Fee_Rate__c objFee2 = new QAF_Fee_Rate__c( Start_Date__c=System.today()+7 ,End_Date__c = System.today() + 17, Type__c = 'SNF', X100k_and_more_Bed_Days_Rate__c=23, Normal_Bed_days_Rate__c=22);
                    list<QAF_Fee_Rate__c> lstObjfee = new List<QAF_Fee_Rate__c>();
                    lstObjfee.add(objFee1);
                    lstObjfee.add(objFee2);
                    try{
                        insert lstObjfee;
                    }
                    catch(exception e){
                        system.debug(e);
                    }
                   
                    Test.stopTest();
                
                    }


                static testMethod void validateStartEnd3() {

                    QAF_Fee_Rate__c objFeeEmptyEnd = new QAF_Fee_Rate__c( Start_Date__c=System.today() ,End_Date__c = System.today() + 5, Type__c = 'SNF', X100k_and_more_Bed_Days_Rate__c=23, Normal_Bed_days_Rate__c=22);
                    insert objFeeEmptyEnd;
                    QAF_Fee_Rate__c objFeeEmptyEnd2 = new QAF_Fee_Rate__c( Start_Date__c=System.today()+6 ,End_Date__c = System.today() + 11, Type__c = 'SNF', X100k_and_more_Bed_Days_Rate__c=23, Normal_Bed_days_Rate__c=22);
                    insert objFeeEmptyEnd2;
                     
                    Test.startTest();
                    QAF_Fee_Rate__c objFee1 = new QAF_Fee_Rate__c( Start_Date__c=System.today()-1 ,End_Date__c = System.today()+20, Type__c = 'SNF', X100k_and_more_Bed_Days_Rate__c=23, Normal_Bed_days_Rate__c=22);
                    QAF_Fee_Rate__c objFee2 = new QAF_Fee_Rate__c( Start_Date__c=System.today()+7 ,End_Date__c = System.today() + 9, Type__c = 'SNF', X100k_and_more_Bed_Days_Rate__c=23, Normal_Bed_days_Rate__c=22);
                    list<QAF_Fee_Rate__c> lstObjfee = new List<QAF_Fee_Rate__c>();
                    lstObjfee.add(objFee1);
                    lstObjfee.add(objFee2);
                    try{
                        insert lstObjfee;
                    }
                    catch(exception e){
                        system.debug(e);
                    }
                   
                    Test.stopTest();
                
                    }
        
    }