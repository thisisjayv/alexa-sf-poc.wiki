trigger QAFRateTrigger on QAF_Fee_Rate__c (before insert, before update) {


 if (Trigger.isBefore){
        QAFTriggerHandler.validateQAFEndDate(Trigger.new); 
        QAFTriggerHandler.validateQAFStartEndDate (Trigger.new);     
    }
      
      

}