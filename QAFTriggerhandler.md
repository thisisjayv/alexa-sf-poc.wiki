public class QAFTriggerHandler {



  // Method to validate and check the End date of the type.
   public static void validateQAFEndDate(List<QAF_Fee_Rate__c> listQAFRecords){
   
     map<string,List<QAF_Fee_Rate__c>> mapNEWQAFTypeAll = new map<string,List<QAF_Fee_Rate__c>>();
     map<string,List<QAF_Fee_Rate__c>> mapNEWQAFTypeEndateNull = new map<string,List<QAF_Fee_Rate__c>>();
     map<string,List<QAF_Fee_Rate__c>> mapEXTQAFTypeEndDateNull = new map<string,List<QAF_Fee_Rate__c>>();


       // if insert or update
      if(trigger.isinsert || trigger.isupdate){
      
      // This logic is to get the type of all the records being inserted/updated with empty endDate.
        List<QAF_Fee_Rate__c> lstQAFTemp ;
         for(QAF_Fee_Rate__c objqaf : listQAFRecords){
             if(objqaf.End_Date__c == null){
                  if(mapNEWQAFTypeEndateNull.containskey(objqaf.Type__c)){
                     lstQAFTemp = mapNEWQAFTypeEndateNull.get(objqaf.Type__c);
                     lstQAFTemp.add(objqaf);
                     mapNEWQAFTypeEndateNull.put(objqaf.Type__c,lstQAFTemp);
                 }
                 else{
                      lstQAFTemp = new List<QAF_Fee_Rate__c>();
                      lstQAFTemp.add(objqaf);
                      mapNEWQAFTypeEndateNull.put(objqaf.Type__c,lstQAFTemp);
                 }
             }  
             
             if(mapNEWQAFTypeAll.containskey(objqaf.Type__c)){
                     lstQAFTemp = mapNEWQAFTypeAll.get(objqaf.Type__c);
                     lstQAFTemp.add(objqaf);
                     mapNEWQAFTypeAll.put(objqaf.Type__c,lstQAFTemp);
                 }
                 else{
                      lstQAFTemp = new List<QAF_Fee_Rate__c>();
                      lstQAFTemp.add(objqaf);
                      mapNEWQAFTypeAll.put(objqaf.Type__c,lstQAFTemp);
                 }
         }
         system.debug('--->'+mapNEWQAFTypeAll);
         //Condition to check if multiple records are being inserted(bulk load) with same type and empty End date then stop the loading.
         for(QAF_Fee_Rate__c objqaf : listQAFRecords){
             if(mapNEWQAFTypeEndateNull.containskey(objqaf.Type__c) && mapNEWQAFTypeEndateNull.get(objqaf.Type__c).size()>1){
                  objqaf.addError('Multple records of same type being inserted is having empty end date, please correct the data and try loading.');
             }
         }
        
             // If the excel looks good then
             //Query the existing records with empty end date and group by type
            for(QAF_Fee_Rate__c objqaf : [select id, End_Date__c, Start_Date__c,Type__c from QAF_Fee_Rate__c where Type__c IN : mapNEWQAFTypeAll.keyset() and End_Date__c = null]){
                  if(mapEXTQAFTypeEndDateNull.containskey(objqaf.Type__c)){
                         lstQAFTemp = mapEXTQAFTypeEndDateNull.get(objqaf.Type__c);
                         lstQAFTemp.add(objqaf);
                         mapEXTQAFTypeEndDateNull.put(objqaf.Type__c,lstQAFTemp);
                     }
                     else{
                          lstQAFTemp = new List<QAF_Fee_Rate__c>();
                          lstQAFTemp.add(objqaf);
                          mapEXTQAFTypeEndDateNull.put(objqaf.Type__c,lstQAFTemp);
                     }     
            }
            
            //Loop through the inserted/updated records and Condition to check if any same type record exist in the system with empty end date then error the record.
            system.debug('------>'+mapEXTQAFTypeEndDateNull);
            for(QAF_Fee_Rate__c objqaf : listQAFRecords){
             // Code to check any record exist in the system (during load, of specific type) with empty End date and stop those records
               if( mapEXTQAFTypeEndDateNull.containskey(objqaf.Type__c) && mapEXTQAFTypeEndDateNull.get(objqaf.Type__c) != null && mapEXTQAFTypeEndDateNull.get(objqaf.Type__c).size()>0){
                If(trigger.isUpdate && mapEXTQAFTypeEndDateNull.get(objqaf.Type__c)[0].Id == objqaf.id){
                //  objqaf.addError('Another record exist in the system of same type with empty end date. Please correct the data and try insert or update.');
                }    
                else{ 
                  objqaf.addError('Another record exist in the system of same type with empty end date. Please correct the data and try insert or update.');
                }
               }
             }
            
       }
   }
   
   
   
   // Method to check the Start and End date date being overlap with the existing data.
   public static void validateQAFStartEndDate(List<QAF_Fee_Rate__c> listQAFRecords){
   
     map<string,List<QAF_Fee_Rate__c>> mapNEWQAFTypeAll = new map<string,List<QAF_Fee_Rate__c>>();



       // if insert or update
      if(trigger.isinsert || trigger.isupdate){
      
      // This logic is to get the type of all the records being inserted/updated with empty endDate.
        List<QAF_Fee_Rate__c> lstQAFTemp ;
         for(QAF_Fee_Rate__c objqaf : listQAFRecords){
           //  if(objqaf.End_Date__c != null && objqaf.Start_Date__c != null){
                  if(mapNEWQAFTypeAll.containskey(objqaf.Type__c)){
                     lstQAFTemp = mapNEWQAFTypeAll.get(objqaf.Type__c);
                     lstQAFTemp.add(objqaf);
                     mapNEWQAFTypeAll.put(objqaf.Type__c,lstQAFTemp);
                 }
                 else{
                      lstQAFTemp = new List<QAF_Fee_Rate__c>();
                      lstQAFTemp.add(objqaf);
                      mapNEWQAFTypeAll.put(objqaf.Type__c,lstQAFTemp);
                 }
           //  }   
             
         }
        
         system.debug(mapNEWQAFTypeAll);
         
          for(Integer i = 0; i <= listQAFRecords.size() - 1 ; i++ ){
           //   if(listQAFRecords[i].End_Date__c != null && listQAFRecords[i].Start_Date__c != null){
                  for(Integer j = 0; j <= listQAFRecords.size() - 1 ; j++){
                   if( i != j &&  listQAFRecords[i].Type__c == listQAFRecords[j].Type__c && listQAFRecords[j].End_Date__c != null && listQAFRecords[j].Start_Date__c != null){
                       if( listQAFRecords[j].Start_Date__c <= listQAFRecords[i].Start_Date__c && listQAFRecords[j].End_Date__c >= listQAFRecords[i].Start_Date__c){
                            listQAFRecords[i].addError('Multple records of same Type being inserted is having Date Overlap (start date and End Date), please correct the data and try loading.'); 
                        }
                        else if(listQAFRecords[j].Start_Date__c <= listQAFRecords[i].End_Date__c && listQAFRecords[j].End_Date__c >= listQAFRecords[i].End_Date__c) {
                          listQAFRecords[i].addError('Multple records of same Type being inserted is having Date Overlap (start date and End Date), please correct the data and try loading.'); 
                        }
                        else if( listQAFRecords[i].Start_Date__c <= listQAFRecords[j].Start_Date__c && listQAFRecords[i].End_Date__c >= listQAFRecords[j].Start_Date__c ) {
                          listQAFRecords[i].addError('Multple records of same Type being inserted is having Date Overlap (start date and End Date), please correct the data and try loading.'); 
                        }
                        else if( listQAFRecords[i].Start_Date__c <= listQAFRecords[j].End_Date__c && listQAFRecords[i].End_Date__c >= listQAFRecords[j].End_Date__c ) {
                          listQAFRecords[i].addError('Multple records of same Type being inserted is having Date Overlap (start date and End Date), please correct the data and try loading.'); 
                        }
                     }                  
                  
                  }
            //  }
          }
         List<QAF_Fee_Rate__c> lstQAFFromDB = new List<QAF_Fee_Rate__c> ();
         
         lstQAFFromDB = [select id, End_Date__c, Start_Date__c,Type__c from QAF_Fee_Rate__c where Type__c IN : mapNEWQAFTypeAll.keyset() and End_Date__c != null and Start_Date__c != null  ];//
      
           
            for(Integer i = 0; i <= listQAFRecords.size () - 1 ; i++ ){
              system.debug(listQAFRecords[i].End_Date__c );
              system.debug(listQAFRecords[i].Start_Date__c );
             // if(listQAFRecords[i].End_Date__c != null && listQAFRecords[i].Start_Date__c != null){
                  for(Integer j = 0; j <= lstQAFFromDB.size() - 1 ; j++){
                    system.debug(lstQAFFromDB[j].End_Date__c );
                    system.debug(lstQAFFromDB[j].Start_Date__c );
                   if(   listQAFRecords[i].Type__c == lstQAFFromDB[j].Type__c && lstQAFFromDB[j].End_Date__c != null && lstQAFFromDB[j].Start_Date__c != null){
                       if( lstQAFFromDB[j].Start_Date__c <= listQAFRecords[i].Start_Date__c && lstQAFFromDB[j].End_Date__c >= listQAFRecords[i].Start_Date__c){
                            listQAFRecords[i].addError('Another record exist in the system of same type with Start data and End Date overlap. Please correct the date and try insert or update.'); 
                        }
                        else if(lstQAFFromDB[j].Start_Date__c <= listQAFRecords[i].End_Date__c && lstQAFFromDB[j].End_Date__c >= listQAFRecords[i].End_Date__c) {
                          listQAFRecords[i].addError('Another record exist in the system of same type with Start data and End Date overlap. Please correct the date and try insert or update.'); 
                        }
                        else if( listQAFRecords[i].Start_Date__c <= lstQAFFromDB[j].Start_Date__c && listQAFRecords[i].End_Date__c >= lstQAFFromDB[j].Start_Date__c ) {
                          listQAFRecords[i].addError('Another record exist in the system of same type with Start data and End Date overlap. Please correct the date and try insert or update.'); 
                        }
                        else if( listQAFRecords[i].Start_Date__c <= lstQAFFromDB[j].End_Date__c && listQAFRecords[i].End_Date__c >= lstQAFFromDB[j].End_Date__c ) {
                          listQAFRecords[i].addError('Another record exist in the system of same type with Start data and End Date overlap. Please correct the date and try insert or update.'); 
                        }
                     }                  
                  
                  }
            //  }
          }   
       }
    }

}