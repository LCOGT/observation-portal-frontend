<template>
  <b-col>
    <b-row>
      <b-col>
        <h2>{{ id }} Proposals</h2>
        <template v-if="isScaAdmin">
          <p>Below is a list of all proposals in the {{ id }} Science Collaboration Allocation, which you administer.</p>
          <b-row>
            <b-col md="8">
              <h5>Your SCA Admin Permissions</h5>
              <ul v-if="sca.can_modify_proposal_details || sca.can_modify_memberships || sca.can_modify_time_allocations">
                <li v-if="sca.can_modify_proposal_details">Modify details of proposals in this SCA</li>
                <li v-if="sca.can_modify_memberships">Add, remove, or edit memberships of proposals in this SCA</li>
                <li v-if="sca.can_modify_time_allocations">
                  Modify existing current or future semester time allocations of proposals in this SCA, if all their instrument types are on
                  telescopes in this SCA's collaboration allocations
                </li>
              </ul>
              <p v-else>You do not have any additional permissions to modify proposals in this SCA.</p>
            </b-col>
            <b-col md="4">
              <h5>Collaboration Allocations</h5>
              <b-table
                :items="sca.collaborationallocation_set"
                :fields="allocationFields"
                show-empty
                empty-text="This SCA has no collaboration allocations."
                small
              />
            </b-col>
          </b-row>
        </template>
        <p v-else>Below is a list of all proposals in the {{ id }} Science Collaboration Allocation.</p>
        <p>Click on a Proposal ID to view details<span v-if="isScaAdmin"> and make modifications</span>.</p>
      </b-col>
    </b-row>
    <proposals-table :sca="id" />
  </b-col>
</template>
<script>
import _ from 'lodash';

import ProposalsTable from '@/components/ProposalsTable.vue';

export default {
  name: 'ScaProposalList',
  components: {
    ProposalsTable
  },
  props: {
    id: {
      type: String,
      required: true
    }
  },
  data: function() {
    return {
      allocationFields: [
        { key: 'raw_telescope_name', label: 'Telescope' },
        { key: 'allocation', label: 'Allocation (hours)' }
      ]
    };
  },
  computed: {
    sca: function() {
      return _.get(this.$store.state.profile, ['profile', 'sciencecollaborationallocation']) || {};
    },
    isScaAdmin: function() {
      return this.sca.id === this.id;
    }
  }
};
</script>
